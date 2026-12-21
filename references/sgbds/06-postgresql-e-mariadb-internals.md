# 06 — Internals de PostgreSQL e MariaDB/MySQL

Este manual garante que **Gil (`gil-dba`)** atue com o mesmo rigor de engenharia interna em **PostgreSQL (13–18)** e **MariaDB (10.6–11.x) / MySQL (8.0–8.4)** — jamais tratando motores distintos como se fossem iguais.

---

## PARTE A — POSTGRESQL (13 a 18 / RDS / Aurora / Cloud SQL)

### 1. Internals Essenciais (MVCC, Bloat, HOT, Autovacuum e WAL)
- **MVCC e Dead Tuples:** no PostgreSQL, um `UPDATE` cria uma **nova versão da tupla** e marca a antiga como morta (*dead tuple*). Sem `AUTOVACUUM` saudável, a tabela e seus índices sofrem **Bloat** (crescem sem parar e degradam scans/cache).
- **HOT (Heap-Only Tuples):** pode evitar manutenção de índices quando um `UPDATE` não altera coluna indexada e a nova versão cabe na mesma página. `fillfactor` pode reservar espaço, mas reduz densidade e deve ser ajustado por tabela após medir taxa de HOT, tamanho e I/O.
- **Transaction ID (XID) wraparound:** monitore idade de XIDs, progresso de vacuum/freeze, logs e limites da versão. O PostgreSQL pode entrar em proteção contra wraparound quando limites críticos se aproximam; não espere o limite nem trate “2 bilhões” como limiar operacional.
- **Autovacuum:** os defaults usam thresholds e fatores de escala, além de regras específicas por versão/operação. Em tabelas grandes, um fator percentual pode atrasar manutenção. Calcule threshold efetivo, monitore dead tuples/XID age e ajuste por tabela com teste.
- **Checkpoints e WAL:** dimensione `max_wal_size`, frequência e `checkpoint_completion_target` pelo volume, recovery time, storage e replicação. Mais WAL pode reduzir pressão de checkpoint, mas consome disco e aumenta trabalho de recuperação.
- **Memória:** `shared_buffers` não tem percentual universal ideal. `work_mem` pode ser usado por vários operadores e sessões simultâneas; dimensione com concorrência, paralelismo e operações que realmente precisam dele, evitando elevar globalmente sem teste.
- **Connection pooling (PgBouncer):** avalie pool por workload e modo. Em `transaction` pooling, não dependa de estado de sessão persistente; valide prepared statements e recursos conforme versão/configuração do PgBouncer e driver.

### 2. Escolha Cirúrgica de Índices no PostgreSQL
| Tipo de Índice | Melhor Caso de Uso | Observação Crítica |
| :--- | :--- | :--- |
| **B-Tree** | Igualdade, faixas (`<`, `>`, `BETWEEN`), ordenação e cobertura (`INCLUDE`, conforme versão). | Padrão versátil; deduplicação existe em versões recentes com limites de elegibilidade. |
| **GIN** | `JSONB` (`@>`), arrays (`&&`), Full-Text Search (`tsvector`), `pg_trgm` (`ILIKE '%abc%'`). | Leitura excelente, **escrita mais custosa** (`fastupdate`). |
| **GiST / SP-GiST** | PostGIS (geoespacial), ranges (`daterange`, `tstzrange`) e `EXCLUDE` constraints (impedir sobreposição de agendas/vigências!). | Essencial para integridade temporal avançada. |
| **BRIN** | Tabelas grandes cujos valores têm correlação física (ex.: ingestão temporal). | Compacto, mas potencialmente menos seletivo; efetividade depende de correlação, `pages_per_range` e workload. |
| **Partial & Expression** | `WHERE deleted_at IS NULL`, `WHERE status = 'PENDENTE'`, `LOWER(email)`. | Reduz tamanho do índice e custo de escrita drasticamente. |

> Em produção, avalie `CREATE/DROP INDEX CONCURRENTLY` para reduzir bloqueio de escrita quando suportado e adequado. Há custo/tempo adicionais, restrições transacionais e estados inválidos após falha; cheque a documentação da versão, monitore a operação e valide `pg_index.indisvalid`.

### 3. Concorrência e DDL Seguro no PostgreSQL (Fila de Locks!)
O lock exigido por `ALTER TABLE` depende da suboperação e da versão; algumas mudanças requerem `ACCESS EXCLUSIVE`, outras locks menos restritivos. Um DDL aguardando lock pode criar fila atrás dele e ampliar impacto. Consulte o modo de lock documentado, use `lock_timeout` e observe sessões/fila antes da mudança.

**Guardrail inicial para migration PostgreSQL (ajuste à janela e ao SLO):**
```sql
SET lock_timeout = '3s';
SET statement_timeout = '30s';

-- Exemplo: adicionar FK ou CHECK sem travar leituras/escritas da tabela inteira!
ALTER TABLE public.pedido
    ADD CONSTRAINT fk_pedido_cliente
    FOREIGN KEY (cliente_id) REFERENCES public.cliente(id)
    NOT VALID; -- evita validar todas as linhas durante ADD; ainda requer lock de DDL

-- Valida os dados existentes com SHARE UPDATE EXCLUSIVE (permite SELECT/INSERT/UPDATE/DELETE!)
ALTER TABLE public.pedido
    VALIDATE CONSTRAINT fk_pedido_cliente;
```
- **Exemplos de operações que podem evitar table rewrite (confirme a versão e a expressão):**
  - `ADD COLUMN col tipo NULL` ou `ADD COLUMN col tipo DEFAULT <constante_nao_volatil>` → **rápido (sem rewrite)**.
  - Aumentar `VARCHAR(50)` → `VARCHAR(200)` ou `VARCHAR` → `TEXT` → **rápido**.
  - Mudar `INT` → `BIGINT` ou `NUMERIC(10,2)` → `NUMERIC(12,4)` → **REWRITE TOTAL + LOCK EXCLUSIVO** (exige *Expand & Contract*!).

### 4. Queries de Diagnóstico Somente Leitura (PostgreSQL)
```sql
-- 1. Sessões ativas, queries longas e bloqueios (Blocking Tree)
SELECT
    a.pid,
    pg_blocking_pids(a.pid) AS blocked_by,
    now() - a.query_start   AS duration,
    a.state,
    a.wait_event_type,
    a.wait_event,
    LEFT(a.query, 200)      AS query_preview
FROM pg_stat_activity AS a
WHERE a.state <> 'idle'
  AND a.pid <> pg_backend_pid()
ORDER BY duration DESC;

-- 2. Saúde de Autovacuum, Dead Tuples e XID Age
SELECT
    schemaname || '.' || relname AS table_name,
    n_live_tup,
    n_dead_tup,
    ROUND(100.0 * n_dead_tup / NULLIF(n_live_tup + n_dead_tup, 0), 2) AS dead_pct,
    last_autovacuum,
    age(c.relfrozenxid) AS xid_age
FROM pg_stat_user_tables AS s
JOIN pg_class AS c ON c.oid = s.relid
ORDER BY n_dead_tup DESC
LIMIT 20;
```

---

## PARTE B — MARIADB (10.6–11.x) & MYSQL (8.0–8.4)

### 1. Internals do InnoDB (Por Que PKs e Transações Importam Tanto)
- **Clustered Primary Key:** no InnoDB, linhas são organizadas pela PK e índices secundários carregam a PK como localização. Chaves largas aumentam tamanho de todos os índices secundários e podem pressionar cache; quantifique o efeito no schema real.
- **Undo Logs & History List Length (HLL):** transações de leitura longas sob MVCC podem reter versões e atrasar purge; monitore idade/transação, history list, undo e impacto antes de atribuir lentidão a uma sessão específica.
- **Gap Locks & Next-Key Locks:** no isolamento padrão (`REPEATABLE READ`), InnoDB trava **lacunas entre registros** para evitar *phantom reads*, sendo a principal causa de deadlocks em escritas concorrentes. Avalie `READ COMMITTED` quando a lógica de aplicação não exigir *repeatable read* de sessão (reduz drasticamente *gap locks*!).

### 2. Metadata Locks (MDL) em MariaDB/MySQL
DDL solicita metadata locks compatíveis com a operação. Uma transação longa pode atrasar a aquisição; uma solicitação exclusiva pendente pode, conforme engine/versão, criar fila para operações posteriores na tabela.
- Defina `lock_wait_timeout` de sessão como guardrail inicial quando apropriado; ele é distinto de `innodb_lock_wait_timeout`.
- Inspecione sessões, transações abertas e metadata lock waits; confirme algoritmo/lock do DDL suportado pela versão, engine e tabela.
- `ALGORITHM`/`LOCK` explícitos podem falhar se não suportados; não presuma fallback online seguro. Use teste em cópia e plano de rollback.

### 3. Diferenciais Exclusivos do MariaDB (Não Trate Como MySQL Antigo!)
1. **DDL online:** disponibilidade de `INSTANT`, `INPLACE`, `COPY` e níveis de `LOCK` depende da operação exata, versão, engine, formato de linha e limitações do serviço. Consulte a matriz oficial e solicite comportamento explícito quando suportado; não presuma “online” nem duração curta.
   - Ferramentas como `gh-ost`/`pt-online-schema-change` têm pré-requisitos, overhead e implicações de triggers/replicação; valide elegibilidade, lag, espaço e cutover antes de usar.
2. **System-Versioned Tables (Temporal Tables nativas):**
   - `CREATE TABLE ... WITH SYSTEM VERSIONING` mantém histórico automático de `UPDATE`/`DELETE` sem triggers manuais! **Atenção:** o histórico cresce infinitamente — exija `PARTITION BY SYSTEM_TIME` com rotação ou rotina de `DELETE HISTORY`.
3. **Sequences Nativas (`CREATE SEQUENCE` — MariaDB 10.3+):** mais flexíveis que `AUTO_INCREMENT` (compartilháveis entre tabelas).
4. **Galera Cluster (HA Síncrono):**
   - Atenção ao modo de DDL: **TOI (*Total Order Isolation*)** bloqueia o cluster inteiro durante o DDL! Para DDLs pesados em tabelas grandes, avalie **RSU (*Rolling Schema Upgrade*)** ou migração retrocompatível.
   - Toda tabela em Galera **precisa obrigatoriamente de `PRIMARY KEY`** e engine `InnoDB`.
   - Evite transações gigantes (> 100k linhas ou > 128MB) que disparam *Flow Control* e congelam o cluster.

### 4. Queries de Diagnóstico Somente Leitura (MariaDB / MySQL)
```sql
-- 1. Transações abertas longas (causa de MDL e explosão de Undo/HLL)
SELECT
    trx_id,
    trx_mysql_thread_id,
    trx_state,
    trx_started,
    TIMESTAMPDIFF(SECOND, trx_started, NOW()) AS duration_sec,
    trx_rows_locked,
    trx_rows_modified,
    LEFT(trx_query, 200) AS query_preview
FROM information_schema.innodb_trx
ORDER BY trx_started ASC;

-- 2. Processos travados (ex.: Waiting for table metadata lock)
SHOW FULL PROCESSLIST;

-- 3. Último deadlock e saúde do InnoDB (Buffer Pool, History List Length)
SHOW ENGINE INNODB STATUS;
```
