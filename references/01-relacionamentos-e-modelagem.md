# 01 — Maestria em Relacionamentos e Modelagem OLTP

Este manual é o núcleo de engenharia relacional do **Gil (`gil-dba`)**. A qualidade de um banco de dados é determinada em 80% pela correção dos seus **relacionamentos, chaves e constraints**. Um erro de relacionamento no dia 1 gera bugs silenciosos, dados órfãos, deadlocks e reescritas milionárias no ano 2.

---

## 1. Princípios Inegociáveis de Integridade Referencial

1. **Integridade pertence ao SGBD, nunca só à aplicação:**
   - APIs mudam, scripts de carga rodam por fora, jobs falham e duas requisições concorrentes passam pela validação do C#/EF Core ao mesmo tempo. Só `PRIMARY KEY`, `FOREIGN KEY`, `UNIQUE` e `CHECK` no banco garantem invariantes reais sob concorrência.
2. **Tipos, tamanhos e collations idênticos entre PK e FK:**
   - Se `clientes.id` é `BIGINT`, toda `cliente_id` filha deve ser `BIGINT` (nunca `INT` ou `VARCHAR`).
   - Em chaves texto (evite-as quando possível), tipo (`VARCHAR` vs `NVARCHAR`), tamanho e `COLLATE` devem ser idênticos — divergência gera **`CONVERT_IMPLICIT`** e impede *Index Seek*.
3. **Nulabilidade semântica:**
   - FK `NOT NULL` = relacionamento **obrigatório** (`1..1` do lado pai).
   - FK `NULL` = relacionamento **opcional** (`0..1` do lado pai). Nunca use valores mágicos (`0`, `-1`, `'N/A'`) em OLTP para driblar `NOT NULL` em FK (isso pertence apenas a Dimensões de Data Warehouse!).

---

## 2. Indexação Obrigatória de Foreign Keys (Erro Clássico #1)

| SGBD | Cria índice automático na FK? | Consequência de esquecer o índice na FK |
| :--- | :---: | :--- |
| **SQL Server** | **NÃO** | `DELETE` ou `UPDATE` da PK na tabela pai dispara **Table/Clustered Index Scan** na tabela filha inteira + locks prolongados + **deadlocks**. |
| **PostgreSQL** | **NÃO** | `DELETE`/`UPDATE` no pai dispara **Sequential Scan** na tabela filha + bloqueios severos em `FOR KEY SHARE` / `FOR NO KEY UPDATE`. |
| **MariaDB / MySQL (InnoDB)** | **SIM** (se não houver índice compatível) | Cria automaticamente, mas atenção a índices redundantes quando você cria outro índice composto começando pela mesma coluna. |

### Query de Auditoria — FKs sem Índice (SQL Server)
```sql
SELECT
    OBJECT_SCHEMA_NAME(fk.parent_object_id) AS schema_name,
    OBJECT_NAME(fk.parent_object_id)        AS child_table,
    fk.name                                 AS fk_name,
    COL_NAME(fkc.parent_object_id, fkc.parent_column_id) AS fk_column
FROM sys.foreign_keys AS fk
INNER JOIN sys.foreign_key_columns AS fkc
    ON fk.object_id = fkc.constraint_object_id
WHERE NOT EXISTS (
    SELECT 1
    FROM sys.index_columns AS ic
    WHERE ic.object_id = fkc.parent_object_id
      AND ic.column_id = fkc.parent_column_id
      AND ic.key_ordinal = fkc.constraint_column_id
)
ORDER BY schema_name, child_table, fk_name;
```

### Query de Auditoria — FKs sem Índice (PostgreSQL)
```sql
SELECT
    c.conrelid::regclass AS child_table,
    c.conname            AS fk_name,
    pg_get_constraintdef(c.oid) AS fk_definition
FROM pg_constraint AS c
WHERE c.contype = 'f'
  AND NOT EXISTS (
      SELECT 1
      FROM pg_index AS i
      WHERE i.indrelid = c.conrelid
        AND i.indisvalid
        AND (i.indkey::smallint[])[0:array_length(c.conkey, 1) - 1] = c.conkey
  )
ORDER BY child_table::text, fk_name;
```

---

## 3. Escolha de Chaves Primárias (Impacto Direto em Todos os Relacionamentos)

Em **SQL Server** e **MariaDB/MySQL (InnoDB)**, a chave primária *Clustered* é **copiada fisicamente dentro de todo índice secundário** da tabela e em todas as FKs das tabelas filhas.

| Tipo de PK | Prós | Riscos / Contras | Quando Usar |
| :--- | :--- | :--- | :--- |
| **`INT` / `BIGINT IDENTITY` (ou `GENERATED ALWAYS AS IDENTITY`)** | 4 ou 8 bytes; inserção sequencial (zero page splits); excelente densidade em Buffer Pool e índices secundários. | Não é gerável offline antes do insert; não deve ser exposta crua em URLs públicas se houver risco de enumeração (exponha um `public_id` separado com índice `UNIQUE` se necessário). | **Padrão ouro para OLTP** (especialmente `BIGINT` para tabelas transacionais/eventos). |
| **`UUIDv7` / `NEWSEQUENTIALID()`** | 16 bytes; ordenável temporalmente (evita fragmentação severa de B-Tree); gerável na aplicação/distribuído. | 2x maior que `BIGINT` em toda FK e índice secundário; no SQL Server `UNIQUEIDENTIFIER` tem ordenação especial de bytes (usar `NEWSEQUENTIALID()` ou mapeamento adequado). | Sistemas distribuídos, offline-first ou sincronização multi-região. |
| **`UUIDv4` (aleatório — `NEWID()` / `gen_random_uuid()`)** | Fácil de gerar na app. | **Catastrófico como Clustered PK** em alta escrita: page splits constantes, fragmentação > 70%, explosão de I/O e Transaction Log/WAL. | **Evite como Clustered PK.** Se exigido por contrato externo, mantenha `BIGINT` como Clustered PK e `UUIDv4` como `UNIQUE NONCLUSTERED`. |
| **Chave Natural (ex.: CPF, CNPJ, Código)** | Sem join extra para exibir código. | Muda ao longo do tempo (erros de digitação, fusões, formatos); larga (strings); exige `ON UPDATE CASCADE` perigoso. | Apenas em tabelas de domínio estáticas e imutáveis (ex.: código ISO-3166 `BR`, moeda `BRL`). |

---

## 4. Padrões de Cardinalidade (Implementação Correta)

### 4.1 Relacionamento 1:1 (Um para Um)
- **Identificador (obrigatório / extensão de entidade):** a tabela filha usa a própria PK como FK.
  ```sql
  CREATE TABLE dbo.usuario (
      id BIGINT IDENTITY(1,1) NOT NULL CONSTRAINT pk_usuario PRIMARY KEY
  );

  CREATE TABLE dbo.usuario_perfil_fiscal (
      usuario_id BIGINT NOT NULL
          CONSTRAINT pk_usuario_perfil_fiscal PRIMARY KEY
          CONSTRAINT fk_usuario_perfil_fiscal_usuario REFERENCES dbo.usuario(id),
      regime_tributario TINYINT NOT NULL
  );
  ```
- **Opcional independente:** use `FK` + `UNIQUE` constraint (ou índice `UNIQUE` filtrado se `NULL` for permitido em múltiplas linhas no SQL Server — lembre-se que no SQL Server um `UNIQUE` padrão permite apenas **um** `NULL`!).

### 4.2 Relacionamento 1:N (Um para Muitos)
- FK sempre no lado **N** + índice explícito na FK (preferencialmente composto com as colunas de filtro mais comuns, ex.: `(pedido_id, status)` ou `(cliente_id, criado_em DESC)`).

### 4.3 Relacionamento N:N (Muitos para Muitos — Tabela Associativa)
- **Padrão limpo:** `PRIMARY KEY (entidade_a_id, entidade_b_id)` + índice reverso `CREATE INDEX ix_... ON associativa (entidade_b_id, entidade_a_id)`.
- **Quando adicionar Surrogate PK na tabela associativa?** Somente se:
  1. Outra tabela precisar referenciar essa associação específica; ou
  2. O mesmo par `(a, b)` puder ocorrer múltiplas vezes em vigências diferentes (nesse caso, mantenha `UNIQUE (a_id, b_id, inicio_vigencia)`).

### 4.4 Relacionamentos Ternários e Temporais
- Nunca "quebre" um relacionamento ternário real (ex.: *Fornecedor × Produto × Projeto = Preço Negociado*) em três binários N:N — você perde a semântica de qual combinação existe de fato!
- Em relacionamentos com vigência (`valid_from`, `valid_to`), adicione `CHECK (valid_to IS NULL OR valid_to > valid_from)` e proteja contra sobreposição de janelas.

---

## 5. Herança e Polimorfismo sem Quebrar Integridade

### Anti-Pattern a BLOQUEAR Sempre: Polimorfismo Sem FK (`entidade_tipo` + `entidade_id`)
```sql
-- PROIBIDO: impossível criar FK real, gera registros órfãos e queries lentas
CREATE TABLE dbo.anexo (
    id BIGINT PRIMARY KEY,
    entidade_tipo VARCHAR(30) NOT NULL, -- 'PEDIDO', 'CONTRATO', 'CHAMADO'
    entidade_id BIGINT NOT NULL         -- sem integridade referencial!
);
```

### As 3 Alternativas Corretas

#### A) Exclusive Arcs (Melhor para 2 a 5 entidades pais distintas)
```sql
CREATE TABLE dbo.anexo (
    id          BIGINT IDENTITY(1,1) NOT NULL CONSTRAINT pk_anexo PRIMARY KEY,
    pedido_id   BIGINT NULL CONSTRAINT fk_anexo_pedido   REFERENCES dbo.pedido(id),
    contrato_id BIGINT NULL CONSTRAINT fk_anexo_contrato REFERENCES dbo.contrato(id),
    chamado_id  BIGINT NULL CONSTRAINT fk_anexo_chamado  REFERENCES dbo.chamado(id),
    caminho     NVARCHAR(500) NOT NULL,
    CONSTRAINT ck_anexo_exclusive_arc CHECK (
        (CASE WHEN pedido_id   IS NOT NULL THEN 1 ELSE 0 END +
         CASE WHEN contrato_id IS NOT NULL THEN 1 ELSE 0 END +
         CASE WHEN chamado_id  IS NOT NULL THEN 1 ELSE 0 END) = 1
    )
);
-- Índices filtrados (enxutos e cirúrgicos!)
CREATE INDEX ix_anexo_pedido   ON dbo.anexo(pedido_id)   WHERE pedido_id   IS NOT NULL;
CREATE INDEX ix_anexo_contrato ON dbo.anexo(contrato_id) WHERE contrato_id IS NOT NULL;
CREATE INDEX ix_anexo_chamado  ON dbo.anexo(chamado_id)  WHERE chamado_id  IS NOT NULL;
```

#### B) Table-Per-Type (TPT / Supertype-Subtype — Melhor quando há muitos subtipos e atributos específicos)
```sql
CREATE TABLE dbo.pessoa (
    id   BIGINT IDENTITY(1,1) NOT NULL CONSTRAINT pk_pessoa PRIMARY KEY,
    tipo CHAR(2) NOT NULL CONSTRAINT ck_pessoa_tipo CHECK (tipo IN ('PF', 'PJ')),
    CONSTRAINT uq_pessoa_id_tipo UNIQUE (id, tipo) -- chave composta para travar o subtipo!
);

CREATE TABLE dbo.pessoa_fisica (
    pessoa_id BIGINT NOT NULL CONSTRAINT pk_pessoa_fisica PRIMARY KEY,
    tipo      AS (CAST('PF' AS CHAR(2))) PERSISTED NOT NULL,
    cpf       CHAR(11) NOT NULL CONSTRAINT uq_pessoa_fisica_cpf UNIQUE,
    CONSTRAINT fk_pf_pessoa FOREIGN KEY (pessoa_id, tipo) REFERENCES dbo.pessoa(id, tipo)
);
```
> **Truque de Nível IV:** A FK composta `(pessoa_id, tipo)` com coluna computada/fixa `'PF'` torna **fisicamente impossível** cadastrar uma linha em `pessoa_fisica` apontando para uma `pessoa` do tipo `'PJ'`!

#### C) Table-Per-Hierarchy (TPH — Melhor para poucos atributos exclusivos e máxima velocidade de leitura)
- Tabela única com coluna `tipo` + `CHECK` constraints garantindo que colunas exclusivas de um tipo sejam `NOT NULL` nele e `NULL` nos demais.

---

## 6. Hierarquias e Autorrelacionamentos

| Padrão | Leitura de Subárvore | Escrita / Mover Nó | Integridade FK | Melhor Caso de Uso |
| :--- | :--- | :--- | :---: | :--- |
| **Adjacency List** (`parent_id`) | Média (CTE recursiva) | Excelente (`O(1)`) | Sim (nativa) | Árvores rasas (< 10 níveis), escrita frequente (categorias, organogramas). |
| **Closure Table** (`ancestor`, `descendant`, `depth`) | Excelente (`O(1)` join) | Moderada (insere/atualiza caminhos) | Sim (duas FKs) | Árvores médias/grandes com muitas consultas de ancestrais/descendentes (permissões, centros de custo). |
| **`hierarchyid` (SQL Server) / `ltree` (PG)** | Excelente (índice B-Tree/GiST) | Moderada | Não nativa (requer cuidado) | Hierarquias estáveis com leitura pesada por prefixo/caminho. |
| **Nested Sets** (`lft`, `rgt`) | Excelente | **Péssima** (recalcula metade da tabela com lock) | Não nativa | **Evite em OLTP com escrita concorrente.** Só para dados quase estáticos. |

> **Regra de segurança em CTE Recursiva:** Sempre previna loops infinitos com `OPTION (MAXRECURSION 100)` no SQL Server ou `CYCLE id SET is_cycle USING path` no PostgreSQL 14+.

---

## 7. Ações Referenciais (`ON DELETE` / `ON UPDATE`) e Soft Delete

1. **Padrão seguro:** `ON DELETE NO ACTION` (ou `RESTRICT`).
2. **Quando BLOQUEAR `ON DELETE CASCADE`:**
   - Tabelas com > 100k linhas ou múltiplas camadas em cascata (`A -> B -> C -> D`): um único `DELETE` no pai trava milhares/milhões de linhas, estoura o Transaction Log/WAL, gera replication lag e pode apagar dados fiscais/auditáveis por acidente.
   - Prefira exclusão controlada em lotes ou arquivamento explícito.
3. **Soft Delete (`deleted_at` / `is_deleted`) sem Bugs:**
   - **Problema:** `UNIQUE (email)` impede recadastrar um usuário deletado logicamente.
   - **Solução (SQL Server & PostgreSQL):**
     ```sql
     CREATE UNIQUE INDEX uq_usuario_email_ativo
         ON dbo.usuario(email)
         WHERE deleted_at IS NULL;
     ```
   - **Atenção:** Soft delete não aciona FK quando o pai é "deletado logicamente" — exija validação de estado ativo do pai ou trigger/transação consistente para evitar filhos ativos apontando para pai deletado logicamente.

---

## 8. Armadilhas Clássicas de ORM / Entity Framework Core (Revisão do Rafael `.NET`)

Sempre que revisar migrations e código de acesso a dados gerados por EF Core, verifique:

1. **Cascade Delete implícito do EF Core:** por padrão, relacionamentos `Required` no EF Core geram `onDelete: ReferentialAction.Cascade`! Exija `DeleteBehavior.Restrict` ou `DeleteBehavior.NoAction` em entidades de domínio/negócio.
2. **Shadow Properties indesejadas:** FKs duplicadas (`ClienteId` e `ClienteId1`) geradas por mapeamento incompleto de navegação no Fluent API.
3. **Strings sem `HasMaxLength`:** EF Core gera `NVARCHAR(MAX)` por padrão — impede uso como chave de índice, infla *Memory Grants* no SQL Server e degrada performance. Exija tamanho explícito em toda string.
4. **Precisão decimal omitida:** `decimal` sem `HasPrecision(18, 2)` gera warning ou truncamento silencioso.
5. **N+1 e Cartesian Explosion:** `Include()` encadeado em múltiplas coleções `1:N` gera produto cartesiano gigantesco → avalie `.AsSplitQuery()` (cuidado com consistência entre queries sem transação `SNAPSHOT`/RCSI) ou projeção direta com `.Select(...)` em DTOs!
6. **Tracking desnecessário:** consultas somente leitura devem usar `.AsNoTracking()`.
7. **`DateTime` vs `DateTimeOffset`:** para eventos globais/auditoria, padronize UTC explícito (`DATETIME2` UTC ou `DATETIMEOFFSET` / `TIMESTAMPTZ`).
