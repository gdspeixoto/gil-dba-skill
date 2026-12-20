# 07 — Zero-Downtime Migrations, Segurança/LGPD, DR & Runbooks de Incidentes

Este manual cobre a operação de **SRE de Dados (Nível IV)**: evoluir bancos de dados em produção sem indisponibilidade, blindar segurança/LGPD, garantir recuperabilidade real (DR) e conduzir triagem cirúrgica de incidentes.

---

## 1. Zero-Downtime Migrations — Padrão *Expand & Contract*

Em deploys modernos (*Rolling Deploy* / *Blue-Green*), **código antigo (v1) e código novo (v2) rodam simultaneamente contra o mesmo banco**. Qualquer alteração incompatível com v1 quebra produção imediatamente.

### Os 4 Passos Obrigatórios para Breaking Changes
*(Renomear coluna/tabela, alterar tipo com rewrite, dividir/unir tabelas, tornar coluna `NOT NULL` em tabela populada, remover coluna/tabela)*

```text
FASE 1 (EXPAND)   → Adiciona nova estrutura retrocompatível (coluna nullable / nova tabela).
                    Deploy da App v1 continua funcionando 100%.

FASE 2 (MIGRATE)  → Deploy da App v2 fazendo DUAL-WRITE (escreve na coluna antiga e na nova).
                    Executa BACKFILL em lotes pequenos com throttling (controlando IOPS, Log/WAL e Lag).

FASE 3 (SWITCH)   → Valida 100% de paridade entre coluna antiga e nova.
                    Aplica constraint NOT NULL / FK sem lock longo.
                    Deploy da App v3 lendo da nova coluna e parando de escrever na antiga.

FASE 4 (CONTRACT) → Após janela segura de observação (ex.: 1 release ou 7 dias),
                    remove a coluna/tabela legada.
```

### Exemplo Prático: Tornar Coluna `NOT NULL` em Tabela de 50M de Linhas Sem Travar Produção

#### PostgreSQL
```sql
SET lock_timeout = '3s';
-- 1. Adiciona CHECK como NOT VALID (lock de milissegundos, sem scan!)
ALTER TABLE public.pedido
    ADD CONSTRAINT ck_pedido_status_not_null CHECK (status IS NOT NULL) NOT VALID;

-- 2. Valida registros existentes sem bloquear leituras/escritas
ALTER TABLE public.pedido VALIDATE CONSTRAINT ck_pedido_status_not_null;

-- 3. No PG 12+, SET NOT NULL reutiliza o CHECK validado e não faz table scan!
ALTER TABLE public.pedido ALTER COLUMN status SET NOT NULL;

-- 4. Remove o CHECK redundante
ALTER TABLE public.pedido DROP CONSTRAINT ck_pedido_status_not_null;
```

#### SQL Server
```sql
-- 1. Backfill em lotes (WHILE TOP 5000 + WAITFOR DELAY) até zero NULLs.
-- 2. Se usar WITH NOCHECK para instalar o guardrail sem validar o histórico,
--    depois valide os dados existentes com WITH CHECK CHECK CONSTRAINT;
--    considere o scan/lock dessa validação antes de executar.
-- 3. Avalie se ALTER COLUMN ... NOT NULL exige janela ou Enterprise ONLINE;
--    em tabelas gigantes onde ALTER COLUMN gera lock longo, mantenha CHECK (status IS NOT NULL)
--    como proteção imediata (trusted constraint — usada pelo otimizador!) até a janela adequada.
```

### Regras de Backfill Seguro em Lotes
- **Tamanho do lote:** comece pequeno e ajuste por duração, log/WAL, I/O, locks e lag. Não há limite universal seguro: lock escalation no SQL Server depende de locks, memória, configuração, particionamento e versão; lote abaixo de um número fixo não a impede nem garante ausência de bloqueio.
- **Ordenação determinística por PK:** percorra por faixa de PK (`WHERE id > @last_id AND id <= @last_id + 5000`), nunca usando `OFFSET`.
- **Throttling:** pausa curta (`100ms–500ms`) entre lotes + verificação de *Replication Lag* e espaço livre no Transaction Log/WAL.
- **Checkpointing:** salve o último `id` processado para retomar de onde parou se precisar abortar.

---

## 2. Matriz de Impacto em 8 Dimensões (Checklist de Aprovação)

Classifique cada mudança como **BAIXO / MÉDIO / ALTO / CRÍTICO**:

| # | Dimensão | Perguntas-Chave de Auditoria |
| :-: | :--- | :--- |
| 1 | **Relacionamentos & Integridade** | Há FK real + índice na FK? Risco de órfãos, cascata massiva ou quebra de unicidade com soft delete? |
| 2 | **Locking & Concorrência** | Qual lock é adquirido (`SCH-M`, `ACCESS EXCLUSIVE`, `MDL`)? Há `lock_timeout`? Risco de fila de locks/deadlock? |
| 3 | **Volumetria, Storage & Log/WAL** | Tamanho atual da tabela + índices? Crescimento de Transaction Log/WAL, TempDB ou Bloat? |
| 4 | **Replicação, HA & BI/ETL** | Causa *Replication Lag* (AG/Streaming/Galera)? Quebra views de DW, ETL ou modelo Tabular SSAS/Power BI? |
| 5 | **Performance & Planos** | Novos índices degradam escrita? Risco de regressão de plano, *Parameter Sniffing* ou *Implicit Conversion*? |
| 6 | **Compatibilidade (App/ORM)** | Compatível com deploy Rolling/Blue-Green (v1 + v2 simultâneas)? EF Core/migrations validados linha a linha? |
| 7 | **Segurança & LGPD** | Envolve PII/dados sensíveis? Exige criptografia, mascaramento, RBAC, RLS ou política de retenção? |
| 8 | **Custos (FinOps)** | Aumenta IOPS, disco, memória VertiPaq, réplicas ou tier cloud de forma desproporcional? |

---

## 3. Segurança, LGPD e Governança de Acesso

1. **Princípio do Menor Privilégio (4 Roles Separadas):**
   - `role_app_rw`: apenas `SELECT/INSERT/UPDATE/DELETE` nas tabelas da aplicação (nunca `CREATE/ALTER/DROP`!).
   - `role_migration`: usada apenas pelo pipeline de CI/CD de migrations.
   - `role_readonly`: usada por BI, suporte diagnóstico e agentes em modo leitura.
   - `role_dba_admin`: acesso administrativo auditado (break-glass / JIT).
2. **Proteção de Dados (PII / LGPD):**
   - Criptografia em trânsito (**TLS 1.2+ obrigatório**) e em repouso (**TDE** / volume criptografado).
   - **Proibido copiar backup de produção cru para Dev/Staging:** exija pipeline de **anonimização / mascaramento** de CPF, e-mail, telefone, salários e tokens antes de restaurar em ambientes não-produtivos.
   - **Direito ao esquecimento (LGPD):** anonimize colunas PII (`nome = 'ANONIMIZADO'`, `cpf = NULL/hash`) preservando a integridade referencial e registros fiscais obrigatórios por lei.
3. **Zero Segredos:** nunca registrar senhas, connection strings ou dados pessoais reais em chats, commits, logs ou relatórios.

---

## 4. Backup, Disaster Recovery (DR) & Capacity Planning

- **Lei #1 de DR:** *"Backup cujo restore não foi testado recentemente não é backup — é esperança."*
- **Defina sempre RPO e RTO explícitos:**
  - **RPO (*Recovery Point Objective*):** perda máxima aceitável de dados (ex.: 5 minutos → exige backup de Log/WAL contínuo + PITR).
  - **RTO (*Recovery Time Objective*):** tempo máximo aceitável de indisponibilidade (define se precisa de HA automática — AG / Patroni / Galera — ou apenas restore).
- **Regra 3-2-1 + Imutabilidade:** 3 cópias, 2 mídias/regiões, 1 cópia **imutável/air-gapped** (proteção contra ransomware).
- **Validação obrigatória:** `WITH CHECKSUM` + teste periódico automatizado de `RESTORE` (SQL Server), `pgBackRest verify` + restore em sandbox (PostgreSQL), `mariabackup --prepare` + restore de teste (MariaDB).

---

## 5. Runbook de Triagem de Incidentes em Produção (Primeiros 5 Minutos)

Quando houver alerta de lentidão severa, timeouts ou queda em produção, siga esta ordem (sempre **somente leitura** primeiro!):

1. **Estancar o sangramento / Identificar o sintoma dominante:**
   - **Bloqueios / Travamento geral?** → Verifique a **Blocking Chain** (sessão raiz bloqueadora — *head blocker*), transações abertas antigas (`idle in transaction` / `innodb_trx` / `sys.dm_exec_requests`) ou DDL preso em fila de lock/MDL.
   - **CPU em 100%?** → Identifique as Top 5 queries por CPU/Logical Reads no momento (muitas vezes regressão de plano recém-compilado / *Parameter Sniffing* / índice removido / deploy recente).
   - **Disco / Log cheio?** → Verifique espaço em disco, crescimento de Transaction Log (SQL Server: `log_reuse_wait_desc` em `sys.databases`), WAL retido por *replication slot* órfão no PostgreSQL (`pg_replication_slots` onde `active = false`!), ou *Undo/binlog* no MariaDB.
   - **Pool de conexões esgotado?** → Verifique se a aplicação está abrindo transações longas com chamadas HTTP externas dentro da transação ou vazando conexões.
2. **Coletar evidências ANTES de matar sessões ou forçar plano:** salve o SQL exato, plano de execução, `blocking_session_id` e Wait Stats.
3. **Mitigação controlada (somente com aprovação de Gabriel/Miguel):** encerrar *head blocker* identificado, forçar plano saudável no Query Store, pausar job batch/ETL ofensivo ou escalar temporariamente.
4. **Post-mortem sem culpa:** documentar causa raiz, linha do tempo, correção definitiva (índice, query, timeout, alerta) e prevenção de recorrência.
