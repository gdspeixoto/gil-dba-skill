# 03 — High Performance SQL Server (Princípios de Benjamin Nevarez)

Este manual codifica o diagnóstico e a engenharia de performance profunda para **Microsoft SQL Server (2016–2025, Azure SQL DB e Managed Instance)** com base nos princípios de ***High Performance SQL Server* (Benjamin Nevarez)**.

---

## 1. Arquitetura do Query Optimizer & Estimativa de Cardinalidade (CE)

O Query Optimizer do SQL Server é um otimizador baseado em custo (*cost-based*), que segue o pipeline:
`Parsing → Binding/Algebrizer → Simplificação → Trivial Plan → Cost-Based Optimization (Fases 0, 1, 2)`.

> **Princípio central:** O otimizador **não** procura exaustivamente o plano matematicamente perfeito — ele busca um plano **"bom o suficiente" dentro de um orçamento de tempo de compilação**. Quando ele escolhe um plano ruim, quase sempre a culpa está em **estimativas de cardinalidade erradas**, **índices ausentes/mal desenhados** ou **predicados opacos**.

### Causas Raiz de Erro de Cardinalidade (`Estimated Rows` vs `Actual Rows`)
1. **Estatísticas desatualizadas ou amostra (`SAMPLE`) distorcida:**
   - Histogramas têm no máximo **200 steps** (`RANGE_HI_KEY`). Tabelas gigantes ou com forte *skew* podem ter lacunas entre steps.
   - *Ascending Key Problem:* registros recém-inseridos (ex.: pedidos de hoje) ficam além do último step do histograma.
   - O threshold moderno de auto-update (dinâmico, ~`sqrt(1000 * n)`) ajuda muito, mas tabelas com centenas de milhões de linhas ainda exigem rotina inteligente de `UPDATE STATISTICS` (nunca `FULLSCAN` cego em pico de produção).
2. **Variáveis Locais (`DECLARE @dt DATE = ...; WHERE data >= @dt`):**
   - O valor de variável local é desconhecido em tempo de compilação! O otimizador ignora o histograma e usa heurística fixa (30% para desigualdade, densidade média para igualdade).
   - **Solução:** use parâmetros de Stored Procedure, `sp_executesql` parametrizado ou `OPTION (RECOMPILE)` em queries ad-hoc/relatórios.
3. **Table Variables (`@t`) vs Tabelas Temporárias (`#t`):**
   - `@t` não possui estatísticas de distribuição (histograma), frequentemente estimando 1 linha (ou apenas table cardinality no SQL Server 2019+ com *Deferred Compilation*).
   - Para conjuntos intermediários > 100 linhas usados em joins/agregações: **prefira `#temp`** (com `PRIMARY KEY` / índices).
4. **Correlação entre Colunas:**
   - Ex.: `WHERE marca = 'Ferrari' AND modelo = 'F40'`. O CE legado assume independência; o CE novo (SQL 2014+) usa *exponential backoff*. Quando a estimativa distorce drasticamente, avalie estatísticas multi-coluna ou índices compostos.

---

## 2. Plan Cache, Parameter Sniffing e Query Store

### 2.1 Parameter Sniffing (Diagnóstico e Escada de Soluções)
Quando uma Stored Procedure ou query parametrizada é compilada pela primeira vez, o otimizador "fareja" (*sniffs*) o valor do parâmetro e gera um plano ótimo para **aquele valor**. Se os dados têm forte assimetria (*skew*), outra chamada com um parâmetro de volumetria 1000x maior reutiliza o plano errado (ex.: *Nested Loops* com milhões de *Key Lookups*).

**Escada de soluções (da melhor para a emergencial):**
1. **Melhorar índice / Covering Index (`INCLUDE`):** muitas vezes elimina o *Key Lookup* e torna um único plano ótimo para todos os parâmetros!
2. **Parameter Sensitive Plan Optimization (PSPO — SQL Server 2022+):** mantém até 3 planos variantes no cache por faixa de cardinalidade automaticamente.
3. **`OPTION (RECOMPILE)`:** ideal para relatórios e queries executadas poucas vezes por minuto (custo de compilação desprezível perto do ganho de execução). **Evite** em queries OLTP de 5.000 execuções/segundo (gera pressão de CPU em compilação).
4. **`OPTION (OPTIMIZE FOR UNKNOWN)` ou `OPTIMIZE FOR (@p = <valor_tipico>)`:** estabiliza um plano médio previsível.
5. **Ramificação de código / Dynamic SQL parametrizado:** separar caminho de cliente "pequeno" vs "gigante".

### 2.2 Plan Cache Bloat
- Se o cache está lotado de planos *single-use* ad-hoc, habilite:
  ```sql
  EXEC sp_configure 'show advanced options', 1; RECONFIGURE;
  EXEC sp_configure 'optimize for ad hoc workloads', 1; RECONFIGURE;
  ```
- No **EF Core / ADO.NET**, alinhe tipo e tamanho de parâmetro ao schema e ao contrato do provider. Variações desnecessárias podem fragmentar cache/complicam estimativas, mas não use tamanho fixo arbitrário que trunque valores ou gere conversões.

### 2.3 Query Store (Caixa-Preta Obrigatória de Produção)
- Habilite em todo banco de produção (`OPERATION_MODE = READ_WRITE`, `QUERY_CAPTURE_MODE = AUTO`).
- Permite comparar planos antes/depois de deploys, identificar *Plan Regressions*, analisar *Wait Stats* por query e usar **Plan Forcing** como mitigação rápida enquanto a causa raiz é corrigida.

---

## 3. Memória, TempDB, Paralelismo e Columnstore

### 3.1 Memory Grants e Spills
- Operadores `Sort` e `Hash Match` solicitam *Memory Grant* antes de rodar, baseado em `Estimated Rows × Estimated Row Size` (SQL Server estima 50% do tamanho declarado de colunas `VARCHAR`/`NVARCHAR`! Declarar `NVARCHAR(4000)` à toa gera grants gigantescos).
- **Grant pequeno demais → Spill para TempDB** (warning amarelo no plano, I/O brutal).
- **Grant grande demais → `RESOURCE_SEMAPHORE`** (outras queries travam esperando memória).

### 3.2 TempDB (Coração Compartilhado da Instância)
- Configure múltiplos data files de **tamanho inicial e autogrowth idênticos** (regra prática: 1 arquivo por core lógico até 8 arquivos; só aumente além de 8 se comprovar contenção `PAGELATCH_UP` em páginas `PFS/GAM/SGAM`, i.e., recurso `2:1:1`, `2:1:2`, `2:1:3`).
- Coloque TempDB em disco local NVMe/SSD rápido.

### 3.3 Paralelismo (`MAXDOP` e `Cost Threshold for Parallelism`)
- **`Cost Threshold for Parallelism` (CTFP):** o padrão `5` é obsoleto dos anos 90. Ajuste inicialmente para **`30` a `50`** (e refine observando o workload).
- **`MAXDOP`:** `0` é um valor válido cujo efeito depende de configuração e versão; não o proíba sem evidência. Use recomendações da versão/arquitetura (NUMA, cores por nó, workload) como ponto de partida e confirme waits, CPU e duração antes de ajustar.
- **`CXCONSUMER`** (SQL 2016 SP2+ / 2017+) é majoritariamente benigno; investigue **`CXPACKET`** quando acompanhado de alto CPU ou *skew* entre threads.

### 3.4 Columnstore & Batch Mode
- **Clustered Columnstore Index (CCI):** candidato para fatos/analítica com volume e padrão de leitura por coluna adequados. Compressão e ganho variam com distribuição, tipos, cardinalidade, rowgroups, ingestão e versão; compare com rowstore no workload real, inclusive custo de pequenas escritas.
- **Batch Mode on Rowstore (SQL Server 2019+ Enterprise / Azure SQL):** acelera agregações pesadas mesmo em tabelas B-Tree tradicionais.
- Monitore qualidade dos Rowgroups (`sys.dm_db_column_store_row_group_physical_stats`): evite muitos *Delta Stores* abertos ou alta taxa de `deleted_rows` (faça `REORGANIZE` direcionado).

---

## 4. Concorrência, Locking e RCSI

- **Read Committed padrão (pessimista):** leitores bloqueiam escritores e escritores bloqueiam leitores → causa principal de timeouts em sistemas OLTP concorrentes.
- **RCSI (`READ_COMMITTED_SNAPSHOT ON`):** leitores leem a última versão consistente no *Version Store* (TempDB) sem bloquear nem serem bloqueados por escritores! **Altamente recomendado para quase todo OLTP moderno** (valide apenas dimensionamento de TempDB e comportamento de lógica que dependa de bloqueio de leitura).
- **Lock Escalation:** quando uma query adquire > ~5.000 locks de linha/página na mesma tabela, o SQL Server escala para **Table Lock (`X` ou `S`)**, travando o sistema inteiro. Mitigue com **batching < 4.000 linhas** ou índices que reduzam o número de linhas tocadas.

---

## 5. Kit de Diagnóstico Somente Leitura (DMVs Essenciais)

### Top Wait Stats (Ignorando Waits Benignos)
```sql
WITH Waits AS (
    SELECT
        wait_type,
        wait_time_ms / 1000.0 AS wait_s,
        (wait_time_ms - signal_wait_time_ms) / 1000.0 AS resource_s,
        signal_wait_time_ms / 1000.0 AS signal_s,
        waiting_tasks_count AS wait_count,
        100.0 * wait_time_ms / SUM(wait_time_ms) OVER () AS pct
    FROM sys.dm_os_wait_stats
    WHERE wait_type NOT IN (
        'SLEEP_TASK','BROKER_TASK_STOP','BROKER_TO_FLUSH','SQLTRACE_BUFFER_FLUSH',
        'CLR_AUTO_EVENT','CLR_MANUAL_EVENT','LAZYWRITER_SLEEP','RESOURCE_QUEUE',
        'WAITFOR','LOGMGR_QUEUE','CHECKPOINT_QUEUE','REQUEST_FOR_DEADLOCK_SEARCH',
        'XE_TIMER_EVENT','BROKER_EVENTHANDLER','FT_IFTS_SCHEDULER_IDLE_WAIT',
        'ONDEMAND_TASK_QUEUE','SP_SERVER_DIAGNOSTICS_SLEEP','HADR_FILESTREAM_IOMGR_IOCOMPLETION',
        'DIRTY_PAGE_POLL','QDS_PERSIST_TASK_MAIN_LOOP_SLEEP','QDS_CLEANUP_STALE_QUERIES_TASK_MAIN_LOOP_SLEEP',
        'CXCONSUMER','SOS_WORK_DISPATCHER'
    )
      AND waiting_tasks_count > 0
)
SELECT TOP (15)
    wait_type,
    CAST(wait_s AS DECIMAL(16,2))     AS wait_s,
    CAST(resource_s AS DECIMAL(16,2)) AS resource_s,
    CAST(signal_s AS DECIMAL(16,2))   AS signal_s,
    wait_count,
    CAST(pct AS DECIMAL(5,2))         AS pct
FROM Waits
ORDER BY wait_s DESC;
```

### Sessões Ativas e Cadeia de Bloqueios (Blocking Chain)
```sql
SELECT
    r.session_id,
    r.blocking_session_id,
    r.status,
    r.wait_type,
    r.wait_time AS wait_ms,
    r.cpu_time,
    r.logical_reads,
    DB_NAME(r.database_id) AS db_name,
    SUBSTRING(t.text, (r.statement_start_offset/2) + 1,
        ((CASE r.statement_end_offset WHEN -1 THEN DATALENGTH(t.text)
          ELSE r.statement_end_offset END - r.statement_start_offset)/2) + 1) AS running_statement
FROM sys.dm_exec_requests AS r
CROSS APPLY sys.dm_exec_sql_text(r.sql_handle) AS t
WHERE r.session_id <> @@SPID
ORDER BY r.blocking_session_id DESC, r.wait_time DESC;
```

### Índice de Diagnóstico Rápido por Wait Type
| Wait Type | O que significa | Onde investigar primeiro |
| :--- | :--- | :--- |
| `PAGEIOLATCH_SH/EX` | Esperando página vir do disco para o Buffer Pool | Queries fazendo *Index/Table Scans* gigantes, falta de RAM ou I/O lento. |
| `WRITELOG` | Esperando gravação no Transaction Log | Disco do log lento, excesso de commits minúsculos (auto-commit em loop) ou muitos VLFs. |
| `LCK_M_*` | Esperando lock de outra transação | Transações longas, falta de índice em FK/WHERE, ausência de RCSI, Lock Escalation. |
| `SOS_SCHEDULER_YIELD` | CPU saturada (pressão de processamento) | Planos ruins, Scalar UDFs, excesso de *Logical Reads* em memória, falta de SARGability. |
| `RESOURCE_SEMAPHORE` | Queries na fila esperando *Memory Grant* | Estatísticas ruins, `Sort`/`Hash` gigantes, colunas `NVARCHAR(MAX)/4000` superdimensionadas. |
| `ASYNC_NETWORK_IO` | SQL Server já produziu os dados; esperando a aplicação ler | Aplicação consumindo linha a linha lentamente, falta de paginação ou rede lenta (**não é culpa do SQL Server**). |
