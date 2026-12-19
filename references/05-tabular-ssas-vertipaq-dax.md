# 05 — Tabular Modeling em SSAS & Power BI (Marco Russo & Alberto Ferrari)

Este manual consolida a engenharia de **Modelagem Tabular** baseada em ***Tabular Modeling in Microsoft SQL Server Analysis Services* (Marco Russo & Alberto Ferrari)** — cobrindo o motor **VertiPaq**, relacionamentos, *Expanded Tables*, **DAX de alta performance**, particionamento e segurança (**RLS/OLS**).

---

## 1. Internals do Motor VertiPaq (Compressão e Memória)

O **VertiPaq** (motor in-memory do SSAS Tabular, Azure Analysis Services e Power BI) é um banco **colunar**. O custo de memória e velocidade de leitura depende diretamente da **cardinalidade (número de valores distintos)** de cada coluna, não apenas do número de linhas!

### Como o VertiPaq Comprime Colunas
1. **Value Encoding:** para inteiros (aplica operações matemáticas de deslocamento/escala sem dicionário — ultra compacto e rápido).
2. **Hash (Dictionary) Encoding:** cria um dicionário de valores distintos e armazena IDs inteiros na coluna (usado em strings e colunas de alta dispersão).
3. **RLE (Run-Length Encoding):** comprime sequências contíguas de valores repetidos após o VertiPaq ordenar os segmentos pela melhor coluna.

### Regras de Ouro de Otimização VertiPaq
1. **Remova toda coluna não utilizada:** cada coluna desnecessária (especialmente **chaves primárias técnicas de tabelas fato**, GUIDs, logs de auditoria, observações de texto livre) consome memória preciosa e piora a ordenação dos segmentos.
2. **Elimine `DATETIME` de alta precisão em tabelas fato:**
   - Um timestamp com segundos/milissegundos tem milhões de valores distintos → dicionário gigantesco!
   - **Solução obrigatória:** separe em **`DataKey`** (inteiro `YYYYMMDD`, ~365 valores/ano) e, apenas se necessário, **`HoraKey`** (minuto ou hora, 1.440 ou 24 valores distintos).
3. **Reduza precisão numérica:** use `Fixed Decimal` (moeda — 4 casas decimais, armazena como inteiro com *Value Encoding*) ou arredonde decimais desnecessários antes da carga.
4. **Empurre colunas calculadas para o SQL/DW (nunca DAX):** colunas calculadas em DAX não participam da otimização inicial de ordenação de segmentos, aumentam o tempo de `ProcessRecalc` e comprimem pior. Use **Medidas DAX** para cálculos dinâmicos e **SQL/View no DW** para colunas estáticas.
5. **Desative Auto Date/Time** (no Power BI/Tabular) e use sempre uma **`DimCalendario` explícita** marcada como *Date Table*.

---

## 2. Relacionamentos no Modelo Tabular & *Expanded Tables*

### 2.1 Regra Fundamental: 1:* Unidirecional (Dimensão → Fato)
- Relacionamentos **One-to-Many (`1:*`)** com direção de filtro única (`Dimensão → Fato`) são o padrão ouro do Tabular.
- **Por que PROIBIR filtros bidirecionais (`Both`) como padrão?**
  1. Introduzem **ambiguidade** no grafo de relacionamentos (o motor bloqueia ou produz caminhos imprevisíveis).
  2. Degradam severamente a performance (forçam joins custosos propagando filtros da fato gigante de volta para dimensões).
  3. Podem gerar erros sutis de segurança em **RLS**.
- **Alternativa profissional:** mantenha o relacionamento unidirecional no modelo e ative bidirecionalidade **somente na medida específica** que precisar:
  ```dax
  Clientes Com Venda No Periodo :=
  CALCULATE(
      DISTINCTCOUNT( DimCliente[SkCliente] ),
      CROSSFILTER( FatoVendas[SkCliente], DimCliente[SkCliente], BOTH )
  )
  ```
  *(Ou ainda mais rápido: `DISTINCTCOUNT( FatoVendas[SkCliente] )` direto na fato!)*

### 2.2 O Conceito Central do Tabular: *Expanded Tables*
Em DAX/Tabular, toda tabela no lado **N** de um relacionamento `1:*` **se expande logicamente** para incluir todas as colunas de todas as tabelas no lado **1** alcançáveis por relacionamentos ativos.
- Consequência prática: `FILTER( FatoVendas, ... )` não itera só as colunas da fato — ela envolve a **tabela expandida inteira** (fato + todas as dimensões!). Por isso, passar uma tabela inteira para `FILTER()` dentro de `CALCULATE` é um dos piores anti-patterns de DAX.

### 2.3 Padrões Avançados de Relacionamento no Tabular
- **Role-Playing Dimensions (ex.: `DataPedido` vs `DataEntrega`):**
  - Mantenha 1 relacionamento **ativo** (`DataPedido`) e os demais **inativos** (`DataEntrega`), ativando sob demanda com `USERELATIONSHIP`:
    ```dax
    Vendas Por Data Entrega :=
    CALCULATE(
        [Total Vendas],
        USERELATIONSHIP( FatoVendas[SkDataEntrega], DimCalendario[SkData] )
    )
    ```
  - Se o usuário precisar filtrar ou cruzar *Data Pedido* e *Data Entrega* simultaneamente no mesmo visual, crie uma segunda dimensão (`DimDataEntrega`) a partir da mesma view SQL.
- **Granularidade Diferente (ex.: Fato Vendas Diária vs Fato Orçamento Mensal):**
  - Relacione via dimensão compartilhada ou propague filtro virtualmente com **`TREATAS`** (evitando relacionamentos M:N físicos desnecessários):
    ```dax
    Orcamento :=
    CALCULATE(
        SUM( FatoOrcamento[Valor] ),
        TREATAS( VALUES( DimCalendario[AnoMes] ), FatoOrcamento[AnoMes] )
    )
    ```
  - Proteja visuais de exibir orçamento repetido em nível de dia usando `ISINSCOPE( DimCalendario[Data] )`.
- **Integridade Referencial & Blank Row:**
  - Se a Fato tiver uma FK sem correspondência na Dimensão, o VertiPaq injeta automaticamente uma **Blank Row** na dimensão (afetando `COUNTROWS`, `VALUES` vs `DISTINCT` e `ALL` vs `ALLNOBLANKROW`). Garanta integridade referencial no DW (`sk = -1`) para eliminar *blank rows* e permitir `INNER JOIN` em DirectQuery!

---

## 3. DAX de Alta Performance (Formula Engine vs Storage Engine)

Toda query DAX é dividida entre dois motores:
- **Storage Engine (SE):** **multi-thread**, ultra-rápido, lê dados comprimidos do VertiPaq (*xmSQL*) ou envia SQL (DirectQuery) e tem cache próprio.
- **Formula Engine (FE):** **single-threaded**, avalia lógica DAX complexa.

> **Regra de ouro do tuning DAX:** empurre o máximo de filtros e agregações para o **Storage Engine** e minimize **CallbackDataID** e materializações grandes no **Formula Engine**.

### Anti-Patterns Clássicos vs DAX de Nível IV
1. **Nunca filtre tabela inteira em `CALCULATE`:**
   ```dax
   -- ERRADO (materializa tabela expandida inteira no FE!):
   Vendas Aprovadas :=
   CALCULATE( [Total Vendas], FILTER( FatoVendas, FatoVendas[Status] = "APROVADO" ) )

   -- CORRETO (predicado de coluna — roda 100% no SE!):
   Vendas Aprovadas :=
   CALCULATE( [Total Vendas], FatoVendas[Status] = "APROVADO" )
   ```
2. **Use `VAR` sempre para evitar recálculo e clarificar contexto:**
   - Lembre-se: `VAR` é avaliada **no contexto onde é declarada**, não dentro de um `CALCULATE` posterior!
   ```dax
   Variacao YoY % :=
   VAR Atual = [Total Vendas]
   VAR AnoAnterior = CALCULATE( [Total Vendas], SAMEPERIODLASTYEAR( DimCalendario[Data] ) )
   RETURN
       DIVIDE( Atual - AnoAnterior, AnoAnterior )
   ```
3. **Evite `IF` desnecessário dentro de iteradores (`SUMX`):** gera `CallbackDataID` no Storage Engine e impede o uso do cache do SE. Prefira `CALCULATE` com filtros de coluna ou `DIVIDE(a, b)` em vez de `IF(b = 0, BLANK(), a / b)`.
4. **Calculation Groups (SSAS 2019+ / Power BI):**
   - Em vez de criar 50 medidas × 6 variações temporais (300 medidas!), crie **1 Calculation Group** (*Time Intelligence*: Atual, YTD, MTD, PY, YoY, YoY %) usando `SELECTEDMEASURE()`.
   - Atenção rigorosa à **Precedência (`Precedence`)** quando houver múltiplos Calculation Groups (ex.: *Time Intelligence* + *Conversão de Moeda*) e ao uso de `SELECTEDMEASUREFORMATSTRING()`.

---

## 4. Modos de Armazenamento, Particionamento e Segurança

| Modo | Quando Escolher | Cuidados Críticos |
| :--- | :--- | :--- |
| **Import (VertiPaq)** | **Padrão (90%+ dos projetos).** Máxima velocidade e DAX completo. | Controlar cardinalidade, remover colunas não usadas, usar refresh incremental. |
| **DirectQuery** | Exigência real de tempo real (segundos) ou volume impossível em memória. | Banco fonte **precisa** de Columnstore/índices sob medida, integridade referencial ativada (`INNER JOIN`), DAX enxuto e limite de visuais por página. |
| **Composite + Dual + Aggregations** | Bilhões de linhas históricas + análise rápida de resumo. | Tabela agregada em Import, fato detalhada em DirectQuery, dimensões compartilhadas em modo **Dual**. |

### Particionamento e Refresh (Evitando Queda por Falta de Memória)
- **Regra dos 2x de RAM:** um `ProcessFull` em uma tabela inteira mantém a cópia antiga em memória enquanto constrói a nova — exigindo **~2x a memória do modelo** durante o refresh!
- **Solução:** particione tabelas fato grandes por **Mês/Ano** e processe incrementalmente apenas as partições abertas (`ProcessData` nas partições alteradas → `ProcessRecalc` no banco ao final).

### Segurança: Dynamic RLS e OLS
- **RLS (Row-Level Security):** aplique o filtro na **tabela de dimensão/segurança** (ex.: `DimUnidade` ou tabela ponte `SegurancaUsuarioUnidade` com `USERPRINCIPALNAME()`), deixando o relacionamento 1:* propagar o filtro para a fato. **Nunca** escreva expressões RLS complexas diretamente na tabela fato gigante.
- **OLS (Object-Level Security):** use para ocultar completamente tabelas ou colunas sensíveis (ex.: `Salario`, `MargemCusto`) dos metadados de perfis não autorizados.
