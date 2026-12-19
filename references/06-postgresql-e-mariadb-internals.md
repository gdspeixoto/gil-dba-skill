# 06 — PostgreSQL & MariaDB / MySQL Internals

Este manual garante que **Gil (`gil-dba`)** atue com o mesmo rigor de engenharia interna em **PostgreSQL (13–18)** e **MariaDB (10.6–11.x) / MySQL (8.0–8.4)** — jamais tratando motores distintos como se fossem iguais.

---

## PARTE A — POSTGRESQL (13 a 18 / RDS / Aurora / Cloud SQL)

### 1. Internals Essenciais (MVCC, Bloat, HOT, Autovacuum e WAL)
- **MVCC e Dead Tuples:** no PostgreSQL, um `UPDATE` cria uma **nova versão da tupla** e marca a antiga como morta (*dead tuple*). Sem `AUTOVACUUM` saudável, a tabela e seus índices sofrem **Bloat** (crescem sem parar e degradam scans/cache).
- **HOT (Heap-Only Tuples):** se um `UPDATE` **não altera nenhuma coluna indexada** e há espaço livre na mesma página (8KB), o Postgres evita atualizar os índices! Em tabelas com muitos `UPDATE`s, configure `WITH (fillfactor = 80)` (ou `70`) para habilitar HOT updates massivos.
- **Transaction ID (XID) Wraparound:** monitorar sempre `age(datfrozenxid)`. Se se aproximar de 2 bilhões, o Postgres **interrompe todas as escritas** para proteger os dados. `AUTOVACUUM` agressivo e `VACUUM FREEZE` previnem essa catástrofe.
- **Tuning de Autovacuum por Tabela:** tabelas gigantes de alta escrita não devem esperar o padrão `20%` (`autovacuum_vacuum_scale_factor = 0.2`)! Ajuste por tabela (ex.: `autovacuum_vacuum_scale_factor = 0.01`, `autovacuum_vacuum_cost_limit = 1000`).
- **Checkpoints e WAL:** configure `max_wal_size` generoso e `checkpoint_completion_target = 0.9` para espalhar escritas em disco e evitar picos de I/O.
- **Memória:** `shared_buffers` (~25% da RAM, deixando espaço para o OS Page Cache); cuidado com `work_mem` alto demais porque é alocado **por operador de sort/hash por conexão** (com 200 conexões simultâneas, explode a RAM!).
- **Connection Pooling (PgBouncer):** cada conexão Postgres é um processo de SO caro. Em workloads concorrentes, use **PgBouncer em modo `transaction`** (atenção: incompatível com `SET` de sessão persistente, advisory locks de sessão e prepared statements antigos — PgBouncer 1.21+ já suporta protocol-level prepared statements).

### 2. Escolha Cirúrgica de Índices no PostgreSQL
| Tipo de Índice | Melhor Caso de Uso | Observação Crítica |
| :--- | :--- | :--- |
| **B-Tree** | Igualdade, faixas (`<`, `>`, `BETWEEN`), `ORDER BY`, `INCLUDE` (covering). | Padrão para 90% dos casos; deduplicação nativa desde PG 13. |
| **GIN** | `JSONB` (`@>`), arrays (`&&`), Full-Text Search (`tsvector`), `pg_trgm` (`ILIKE '%abc%'`). | Leitura excelente, **escrita mais custosa** (`fastupdate`). |
| **GiST / SP-GiST** | PostGIS (geoespacial), ranges (`daterange`, `tstzrange`) e `EXCLUDE` constraints (impedir sobreposição de agendas/vigências!). | Essencial para integridade temporal avançada. |
| **BRIN** | Tabelas gigantes (> 100M linhas) **append-only** correlacionadas fisicamente com tempo (`created_at`). | 100x–1000x menor que B-Tree! Inútil se os dados forem embaralhados. |
| **Partial & Expression** | `WHERE deleted_at IS NULL`, `WHERE status = 'PENDENTE'`, `LOWER(email)`. | Reduz tamanho do índice e custo de escrita drasticamente. |

> **Regra de ouro em produção:** **SEMPRE** use `CREATE INDEX CONCURRENTLY` e `DROP INDEX CONCURRENTLY` (lembrando que não rodam dentro de `BEGIN ... COMMIT` e que falha deixa índice marcado como `INVALID` — valide sempre em `pg_index.indisvalid`).

### 3. Concorrência e DDL Seguro no PostgreSQL (Fila de Locks!)
Mesmo um `ALTER TABLE` de 1 milissegundo exige **`ACCESS EXCLUSIVE` lock**. Se houver uma query longa de relatório rodando, o `ALTER TABLE` fica na fila esperando — e **TODAS as novas queries (`SELECT`, `INSERT`, `UPDATE`) ficam travadas atrás dele**, derrubando a aplicação!

**Regra obrigatória em TODA migration PostgreSQL:**
```sql
SET lock_timeout = '3s';
SET statement_timeout = '30s';

-- Exemplo: adicionar FK ou CHECK sem travar leituras/escritas da tabela inteira!
ALTER TABLE public.pedido
    ADD CONSTRAINT fk_pedido_cliente
    FOREIGN KEY (cliente_id) REFERENCES public.cliente(id)
    NOT VALID; -- adquire ACCESS EXCLUSIVE apenas por milissegundos (metadata-only)

-- Valida os dados existentes com SHARE UPDATE EXCLUSIVE (permite SELECT/INSERT/UPDATE/DELETE!)
ALTER TABLE public.pedido
    VALIDATE CONSTRAINT fk_pedido_cliente;
```
- **O que é metadata-only (sem table rewrite) no Postgres moderno (PG 11+):**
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
- **Clustered Primary Key:** a tabela **é** a B-Tree da chave primária. **Todo índice secundário armazena a PK inteira** como ponteiro!
  - Se você usa `CHAR(36)` UUIDv4 como PK e tem 6 índices secundários, você multiplica o desperdício de espaço e destrói o **Buffer Pool** (alvo: Buffer Pool Hit Ratio > 99%).
  - **Regra:** prefira `BIGINT UNSIGNED AUTO_INCREMENT` (ou `SEQUENCE` no MariaDB 10.3+) como PK clustered.
- **Undo Logs & History List Length (HLL):** transações abertas por muito tempo (mesmo `SELECT` em `REPEATABLE READ`!) impedem o *Purge Thread* de limpar versões antigas → HLL explode e degrada **todas** as queries da instância.
- **Gap Locks & Next-Key Locks:** no isolamento padrão (`REPEATABLE READ`), InnoDB trava **lacunas entre registros** para evitar *phantom reads*, sendo a principal causa de deadlocks em escritas concorrentes. Avalie `READ COMMITTED` quando a lógica de aplicação não exigir *repeatable read* de sessão (reduz drasticamente *gap locks*!).

### 2. Metadata Locks (MDL) — O Vilão #1 de DDL em MariaDB/MySQL
Qualquer `ALTER TABLE` precisa adquirir **Metadata Lock (MDL)** exclusivo. Se houver uma query lenta ou transação aberta sem commit tocando aquela tabela, o `ALTER` fica em `Waiting for table metadata lock` — e **bloqueia todas as novas conexões** naquela tabela!
- **Prevenção:** sempre configure `SET SESSION lock_wait_timeout = 5;` antes de DDL em produção e verifique transações abertas (`information_schema.innodb_trx`) antes de executar.

### 3. Diferenciais Exclusivos do MariaDB (Não Trate Como MySQL Antigo!)
1. **DDL Online em Camadas (MariaDB 10.4–11.4+):**
   - `ALGORITHM=INSTANT` (10.4+): mudanças de metadados (ex.: adicionar coluna no fim, alterar default, dropar coluna em versões recentes) em **microssegundos**.
   - `ALGORITHM=COPY, LOCK=NONE` como padrão em reconstruções no **MariaDB 11.2+**: permite DML concorrente durante a cópia (lock breve apenas na troca final).
   - Em versões anteriores ou tabelas massivas sob replicação/Galera, use `gh-ost` ou `pt-online-schema-change`.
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
