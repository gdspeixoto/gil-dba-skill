# 02 — Fundamentos de T-SQL (Princípios de Itzik Ben-Gan)

Este manual codifica a disciplina de escrita e revisão de T-SQL inspirada em ***T-SQL Fundamentals* (Itzik Ben-Gan)**. O objetivo é garantir queries **matematicamente corretas, baseadas em conjuntos (set-based), livres de bugs de `NULL` e altamente performáticas**.

---

## 1. Ordem Lógica de Processamento de Queries

Nunca leia ou depure uma query na ordem em que ela é digitada (`SELECT ... FROM ...`). O motor processa **logicamente** nesta sequência exata:

```text
1. FROM        (tabelas, JOINs, APPLY, PIVOT/UNPIVOT)
2. WHERE       (filtro de linhas — rejeita FALSE e UNKNOWN)
3. GROUP BY    (agrupamento em grupos)
4. HAVING      (filtro de grupos — rejeita FALSE e UNKNOWN)
5. SELECT      (avaliação de expressões, Window Functions, aliases, DISTINCT)
6. ORDER BY    (ordenação de apresentação — única fase que pode usar aliases do SELECT)
7. TOP / OFFSET-FETCH (limitação de linhas retornadas)
```

### Erros Clássicos Eliminados pela Ordem Lógica
1. **Filtro da tabela direita de `LEFT OUTER JOIN` no `WHERE`:**
   ```sql
   -- ERRADO: transforma o LEFT JOIN em INNER JOIN!
   SELECT c.id, p.id
   FROM dbo.cliente AS c
   LEFT OUTER JOIN dbo.pedido AS p
       ON p.cliente_id = c.id
   WHERE p.status = 'PAGO'; -- elimina clientes sem pedido (p.status é NULL -> UNKNOWN)!

   -- CORRETO: filtro de matching vai no ON
   SELECT c.id, p.id
   FROM dbo.cliente AS c
   LEFT OUTER JOIN dbo.pedido AS p
       ON p.cliente_id = c.id
      AND p.status = 'PAGO';
   ```
2. **Achar que `SELECT TOP (100) PERCENT ... ORDER BY` em View ordena a saída:**
   - Uma tabela/view/CTE representa um **conjunto relacional não ordenado**. O otimizador ignora `TOP 100 PERCENT ... ORDER BY` em views. A ordem só é garantida pelo `ORDER BY` da query externa.
3. **Referenciar alias do `SELECT` no `WHERE` ou `GROUP BY`:**
   - Inválido porque `SELECT` ocorre na fase 5. Se precisar reutilizar expressão complexa sem repetir texto, use **`CROSS APPLY (VALUES (...))`**!

---

## 2. Lógica de Três Valores (Three-Valued Logic — 3VL)

Em SQL, predicados avaliam para **`TRUE`**, **`FALSE`** ou **`UNKNOWN`** (quando há `NULL`).

| Elemento SQL | `TRUE` | `FALSE` | `UNKNOWN` |
| :--- | :---: | :---: | :---: |
| `WHERE` / `ON` / `HAVING` | Aceita | Rejeita | **Rejeita** |
| `CHECK` Constraint | Aceita | Rejeita | **ACEITA!** |
| `GROUP BY` / `DISTINCT` / `SET` ops (`UNION`, `EXCEPT`, `INTERSECT`) | — | — | Trata `NULL`s como iguais entre si |
| `UNIQUE` (SQL Server padrão) | — | — | Permite no máximo **1** `NULL` |

### Armadilha Fatal: `NOT IN` com Subquery Anulável
```sql
-- PERIGOSO: se houver UM ÚNICO cliente_id NULL em dbo.bloqueio,
-- a query retorna ZERO linhas!
SELECT c.id
FROM dbo.cliente AS c
WHERE c.id NOT IN (SELECT b.cliente_id FROM dbo.bloqueio AS b);

-- CORRETO E MAIS RÁPIDO (Anti Semi Join):
SELECT c.id
FROM dbo.cliente AS c
WHERE NOT EXISTS (
    SELECT 1
    FROM dbo.bloqueio AS b
    WHERE b.cliente_id = c.id
);
```

### Comparação Segura com `NULL`
- No **SQL Server 2022+** e **PostgreSQL**: use `WHERE a.valor IS DISTINCT FROM b.valor` (ou `IS NOT DISTINCT FROM`).
- Em versões anteriores do SQL Server: `WHERE EXISTS (SELECT a.valor EXCEPT SELECT b.valor)`.

---

## 3. Set-Based Thinking (Zero RBAR)

**RBAR (*Row-By-Agonizing-Row*)** — cursores, loops `WHILE` linha-a-linha e *Scalar UDFs* — é o inimigo #1 de escalabilidade em T-SQL.

### 3.1 Quando Trocar Cursores/Loops por Operações em Conjunto
- **Cálculos acumulados / saldos:** substitua cursor por **Window Function** (`SUM(valor) OVER (PARTITION BY conta_id ORDER BY data, id ROWS UNBOUNDED PRECEDING)`).
- **Atualizações condicionadas a outra tabela:** use `UPDATE t SET ... FROM dbo.tabela AS t INNER JOIN ...`.
- **Única exceção válida para `WHILE`:** **batching controlado** em expurgos/backfills massivos para proteger Transaction Log, locks e replicação:
  ```sql
  SET NOCOUNT ON;
  DECLARE @rows INT = 1;

  WHILE @rows > 0
  BEGIN
      DELETE TOP (5000)
      FROM dbo.log_evento
      WHERE criado_em < '2025-01-01T00:00:00';

      SET @rows = @@ROWCOUNT;
      -- Pausa curta para respirar I/O, Log e Replicação
      IF @rows > 0 WAITFOR DELAY '00:00:00.200';
  END;
  ```

### 3.2 Proíba Scalar UDFs — Use Inline Table-Valued Functions (iTVFs)
- **Scalar UDFs** e **Multi-Statement TVFs** bloqueiam paralelismo, mascaram estimativas de cardinalidade (estimam 1 ou 100 linhas fixas) e executam linha a linha.
- **Solução:** reescreva como **iTVF** (um único `RETURN (SELECT ...)`) e invoque com `CROSS APPLY` / `OUTER APPLY` — o otimizador faz *inlining* completo do plano!

---

## 4. Window Functions de Alta Performance

### 4.1 A Diferença Brutal entre `ROWS` e `RANGE`
Quando você escreve `SUM(valor) OVER (PARTITION BY conta_id ORDER BY data)` **sem** especificar o frame, o padrão SQL é **`RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`**:
1. Semântica: agrupa todos os empates da mesma `data` de uma vez (muitas vezes não é o desejado).
2. Performance: força um **On-Disk Window Spool** no TempDB (muito mais lento que o *In-Memory Window Spool* do `ROWS`)!

```sql
-- SEMPRE especifique ROWS explicitamente + coluna de desempate determinística (id)
SELECT
    conta_id,
    data_lancamento,
    id,
    valor,
    SUM(valor) OVER (
        PARTITION BY conta_id
        ORDER BY data_lancamento, id
        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
    ) AS saldo_acumulado
FROM dbo.lancamento;
```
> **Índice perfeito para Window Function (POC Index — Partition, Order, Covering):**
> `CREATE INDEX ix_lancamento_poc ON dbo.lancamento (conta_id, data_lancamento, id) INCLUDE (valor);`
> Com o índice POC, o SQL Server elimina completamente o operador de `Sort`!

### 4.2 Padrões Essenciais com Window Functions e `APPLY`
- **Deduplicação (manter o registro mais recente por chave):**
  ```sql
  WITH cte AS (
      SELECT
          id,
          ROW_NUMBER() OVER (PARTITION BY cliente_id ORDER BY atualizado_em DESC, id DESC) AS rn
      FROM dbo.endereco
  )
  DELETE FROM cte WHERE rn > 1;
  ```
- **Top-N por Grupo (ex.: últimos 3 pedidos de cada cliente):**
  - Se há poucos clientes e milhões de pedidos com índice `(cliente_id, criado_em DESC)`, **`CROSS APPLY (SELECT TOP (3) ...)`** faz *Index Seek* cirúrgico e esmaga `ROW_NUMBER()` em performance.
  - Se todos os clientes serão varridos e a tabela de pedidos é proporcional, `ROW_NUMBER()` com índice POC pode vencer. **Sempre compare os planos reais!**
- **Gaps and Islands (sequências contínuas de datas/IDs):**
  - Agrupe pela diferença `DATEADD(DAY, -ROW_NUMBER() OVER (ORDER BY dt), dt)` (para datas contínuas) ou `id - ROW_NUMBER() OVER (ORDER BY id)` (para inteiros).

---

## 5. SARGability, Datas e Expressões de Tabela

### 5.1 Mantenha Predicados SARGable (Search ARGument-able)
Nunca aplique funções sobre a coluna filtrada no `WHERE` ou `ON`:

```sql
-- NÃO-SARGABLE (força Scan!):
WHERE YEAR(criado_em) = 2026 AND MONTH(criado_em) = 12
WHERE ISNULL(status, 'A') = 'A'
WHERE CAST(criado_em AS DATE) = '2026-12-19'

-- SARGABLE (permite Index Seek!):
WHERE criado_em >= '2026-12-01T00:00:00'
  AND criado_em <  '2027-01-01T00:00:00'
WHERE (status = 'A' OR status IS NULL)
WHERE criado_em >= '2026-12-19T00:00:00'
  AND criado_em <  '2026-12-20T00:00:00'
```
- **Regra de ouro para intervalos de data/hora:** use sempre **intervalo semiaberto `[inicio, fim)`** (`>= inicio AND < proximo_dia`). Nunca use `BETWEEN '2026-12-01' AND '2026-12-31 23:59:59.997'` (quebra com `DATETIME2` e arredondamento de `DATETIME`).
- **Formato literal seguro de data no T-SQL:** use sempre ISO 8601 sem ambiguidade de idioma/DATEFORMAT: `'YYYYMMDD'` (para `DATE`) ou `'YYYY-MM-DDThh:mm:ss'` (com `T` no meio, para `DATETIME`/`DATETIME2`).

### 5.2 Armadilhas do `MERGE` no SQL Server
`MERGE` combina operações, mas sua correção e desempenho dependem da versão, do desenho e do padrão concorrente. `HOLDLOCK` pode fechar uma janela de corrida em padrões específicos; **não é correção universal nem substitui uma constraint `UNIQUE`**.

- Antes de usar, consulte documentação/known issues da versão e teste duplicatas concorrentes, triggers, concorrência e planos.
- Garanta uma chave `UNIQUE` que proteja o invariante mesmo com sessões concorrentes.
- Para upsert crítico, considere uma transação explícita com estratégia de lock apropriada ou operação condicional; capture conflito/duplicata e defina retry idempotente.
- Escolha hints (`UPDLOCK`, `HOLDLOCK`, isolation level) com base no plano e no lock esperado. Hints mudam concorrência e podem introduzir espera/deadlock.
- Não substitua `MERGE` por `UPDATE` seguido de `INSERT` sem proteger atomicamente o intervalo entre as operações.

### 5.3 CTEs: Mito da Materialização
- No SQL Server (e no PostgreSQL 12+ por padrão quando não especificado `MATERIALIZED`), **uma CTE NÃO materializa o resultado em memória/TempDB** — ela é expandida inline como uma *view* temporária.
- Se a mesma CTE cara for referenciada **2 ou mais vezes** na query principal, o SQL Server a executará **múltiplas vezes**! Nesse caso, materialize o resultado intermediário em uma **tabela temporária `#temp`** (com estatísticas reais e índices se necessário — superior a `@table_variable`, que subestima cardinalidade!).
