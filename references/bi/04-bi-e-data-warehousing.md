# 04 — Business Intelligence e Data Warehousing

Este manual define os padrões de **Nível IV** para arquitetura de **Business Intelligence (BI)**, **Data Warehousing (DW)** e pipelines **ETL/ELT**, fundamentados na metodologia dimensional de **Ralph Kimball** e práticas modernas de engenharia analítica.

---

## 1. Separação OLTP vs OLAP & Arquitetura em Camadas

**Padrão recomendado:** não deixe consultas analíticas pesadas e imprevisíveis competir sem controle com o OLTP crítico. Prefira DW/replica/camada analítica quando o volume ou SLO justificar; para consultas leves e governadas, valide impacto, isolamento, limites e capacidade antes de proibir acesso direto.

### Arquitetura em 3 Camadas (DW / Medallion)
1. **Camada Staging / Landing (Bronze):**
   - Extração rápida e fiel das fontes (ERP, CRM, APIs, bancos OLTP), preservando metadados de carga (`_loaded_at`, `_source_system`, `_batch_id`).
   - Sem regras de negócio complexas.
2. **Camada Integration / ODS (Silver):**
   - Limpeza, padronização de tipos, conversão de fuso horário, deduplicação, validação de qualidade de dados e resolução de chaves entre múltiplas fontes.
3. **Camada Presentation / Dimensional (Gold — Data Marts):**
    - **Star Schema** rigoroso, pronto para consumo direto por **SSAS Tabular / Power BI**, ferramentas de BI ou SQL analítico.

### BI como cadeia de decisão

Trate BI como uma cadeia de valor, não como sinônimo de dashboard:

```text
fontes operacionais → integração e qualidade → DW/Data Mart
→ modelo semântico/OLAP ou análise avançada → visualização
→ decisão e ação → feedback sobre resultado
```

- Comece pelas decisões e perguntas do negócio. Para cada métrica, registre definição, owner, grão, filtros, calendário, fonte, frequência de atualização, latência aceitável e regras de acesso.
- Use **dado → informação → conhecimento → decisão** como modelo mental: dados precisam de contexto, semântica e qualidade para sustentar uma decisão. Isso não prova causalidade nem garante que uma visualização levará à ação correta.
- Separe **ODS** (integração operacional atual, normalmente sem modelo dimensional) de **DW** (histórico integrado organizado para análise) e **Data Mart** (recorte analítico de escopo/consumidores definidos). Não use esses termos como nomes intercambiáveis para qualquer banco.
- Diferencie OLAP (consulta e agregação dimensional) de mineração/modelagem preditiva. Padrão estatístico ou correlação não é evidência causal; documente população, período, features, validação e limites de uso do modelo.
- Governança, definição compartilhada de indicadores, acesso e adoção dos usuários fazem parte da arquitetura. Escolher ferramenta antes de resolver semântica e ownership não corrige dados incoerentes.

---

## 2. Star Schema vs Snowflake Schema

| Critério | Star Schema (Padrão Ouro) | Snowflake Schema |
| :--- | :--- | :--- |
| **Estrutura** | 1 Tabela Fato cercada por Dimensões desnormalizadas (1 salto de join). | Dimensões normalizadas em sub-dimensões (múltiplos saltos). |
| **Performance em SQL e VertiPaq** | **Máxima** (menos joins, menos relacionamentos, compressão colunar excelente). | Menor (mais joins/bitmaps, pior legibilidade para negócio). |
| **Uso Recomendado** | **95% dos casos de BI e Tabular Modeling.** | Apenas em cenários específicos de *Outrigger Dimensions* muito grandes ou granularidades intermediárias estritamente justificadas. |

---

## 3. Anatomia das Tabelas Fato

### 3.1 Regra #1 do DW: Declare o Grão (*Grain*) Antes de Tudo
O **grão** define exatamente o que representa **uma única linha** na tabela fato (ex.: *"1 linha por item de pedido faturado"*).
- **Erro fatal:** misturar dois grãos na mesma tabela fato (ex.: colocar `valor_frete_pedido` repetido em cada linha de `item_pedido` → `SUM(valor_frete)` multiplica o frete pelo número de itens!).
- **Solução:** ou rateie o frete explicitamente no grão do item (`valor_frete_rateado`), ou crie uma tabela fato separada no grão do cabeçalho do pedido.

### 3.2 Os 4 Tipos de Tabela Fato
1. **Transaction Fact:** 1 linha por evento discreto (venda, pagamento, chamado aberto). Mais comum e granular.
2. **Periodic Snapshot Fact:** 1 linha por entidade por período fixo (ex.: saldo diário de estoque por produto/filial). Atenção: saldos são **métricas semi-aditivas** (somam entre filiais/produtos, **NÃO** somam ao longo do tempo — usam último valor ou média!).
3. **Accumulating Snapshot Fact:** 1 linha por processo com ciclo de vida bem definido e múltiplas datas de marcos (`sk_data_abertura`, `sk_data_aprovacao`, `sk_data_entrega`, `sk_data_faturamento`) — atualizada conforme o processo avança. Ideal para medir *lead time* entre etapas.
4. **Factless Fact:** só possui chaves de dimensão (sem métrica numérica, ou coluna `qtd = 1`), registrando eventos/cobertura (ex.: presença de aluno em aula, elegibilidade de produto em promoção).

### 3.3 Regras Estruturais da Tabela Fato
- **Estreita e numérica:** apenas FKs inteiras (`INT`/`BIGINT`) apontando para Surrogate Keys das dimensões + *Degenerate Dimensions* (ex.: `numero_nota_fiscal`) + métricas numéricas.
- **Zero `NULL` em FKs de Fato:** mapeie valores ausentes/desconhecidos para membros padrão na dimensão (`sk = -1` *"Não Informado"*, `sk = -2` *"Não Aplicável"*). Isso garante `INNER JOIN` limpo e evita *blank rows* no SSAS Tabular!
- **Aditividade:** classifique toda métrica como **Aditiva** (soma em todas as dimensões), **Semi-Aditiva** (não soma no tempo: saldo, estoque, headcount) ou **Não-Aditiva** (percentuais, preços unitários — **nunca armazene percentuais pré-calculados para somar**; armazene numerador e denominador e calcule a razão na camada semântica/DAX!).

---

## 4. Anatomia das Dimensões e Relacionamentos Especiais

### 4.1 Surrogate Keys (Obrigatórias no DW)
- Toda dimensão deve ter uma chave substituta inteira gerada pelo DW (`sk_cliente INT IDENTITY(1,1)`), mantendo a chave de negócio da origem como atributo (`nk_cliente_id`, `cpf_cnpj`).
- **Exceção prática:** `dim_data` pode usar chave inteira inteligente **`YYYYMMDD`** (ex.: `20261219`, com `-1` para desconhecido) — legível, excelente para particionamento e compressão.

### 4.2 Slowly Changing Dimensions (SCD — Controle de Histórico)
| Tipo | Comportamento | Quando Usar |
| :--- | :--- | :--- |
| **Tipo 0** | Imutável (nunca muda). | Data de nascimento, data de criação original, `dim_data`. |
| **Tipo 1** | Sobrescreve o valor antigo (sem histórico). | Correção de erro de digitação ou atributo cujo histórico não importa para análise. |
| **Tipo 2** | **Cria nova linha** com nova `sk`, `vigencia_inicio`, `vigencia_fim` e `fl_atual = 1`. | **Padrão ouro para histórico analítico** (ex.: mudança de região do vendedor, categoria do cliente, centro de custo). |
| **Tipo 3** | Coluna extra `valor_anterior` na mesma linha. | Quando o negócio quer comparar apenas "atual vs anterior" (ex.: reorganização anual de território). |
| **Tipo 4** | Mini-dimensão separada para atributos que mudam muito rápido. | Evitar explosão de linhas na dimensão principal (ex.: faixa de renda/score mensal de milhões de clientes). |
| **Tipo 6** | Híbrido (1 + 2 + 3): mantém histórico em linhas (Tipo 2) + coluna `valor_atual` atualizada em todas as linhas (Tipo 1). | Quando o negócio exige analisar tanto "como era na época" quanto "pela classificação atual". |

### 4.3 Padrões Especiais de Dimensão
- **Dimensões Conformadas:** mesma `dim_data`, `dim_cliente`, `dim_unidade` compartilhada entre múltiplos Data Marts (Vendas, Financeiro, Chamados) para permitir *drill-across* consistente.
- **Role-Playing Dimensions:** uma única tabela física `dim_data` referenciada múltiplas vezes pela fato (`sk_data_pedido`, `sk_data_faturamento`, `sk_data_entrega`).
- **Junk Dimension:** agrupa várias flags/indicadores de baixa cardinalidade (`fl_urgente`, `tipo_pagamento`, `canal_origem`) em uma única dimensão enxuta em vez de criar 10 FKs soltas na fato.
- **Degenerate Dimension:** identificador transacional sem atributos próprios (ex.: `numero_pedido`, `numero_chamado`) mantido diretamente na fato.
- **Bridge Table (Muitos-para-Muitos em BI):** quando uma linha de fato se relaciona a múltiplos membros de uma dimensão (ex.: 1 venda com múltiplos vendedores, ou 1 chamado com múltiplas tags). Use **fator de ponderação (`weighting_factor` somando `1.0`)** para evitar dupla contagem em somas, ou deixe explícito quando a análise é sem ponderação (*impact report*).

---

## 5. ETL / ELT Confiável e Idempotente

1. **Idempotência obrigatória:** rodar o pipeline de hoje 2 vezes seguidas deve produzir **exatamente o mesmo resultado** (nunca duplicar linhas na fato!). Use *watermarking* + *staging swap* / `MERGE` / *delete-insert por partição/janela*.
2. **Ordem de carga:** sempre carregue e atualize **Dimensões primeiro** → depois carregue **Fatos** (resolvendo as `sk`s vigentes na data do evento para SCD Tipo 2!).
3. **Late-Arriving Dimensions:** se chegar um fato referenciando um cliente que ainda não veio no cadastro, crie um **membro inferido (*inferred member*)** na dimensão com `fl_inferido = 1` para não rejeitar nem travar o fato; quando o cadastro real chegar, atualize o membro inferido (Tipo 1).
4. **Late-Arriving Facts:** ao receber um fato atrasado de meses atrás, busque a `sk` da dimensão SCD Tipo 2 **vigente na data do evento** (`data_evento BETWEEN vigencia_inicio AND vigencia_fim`), não a linha `fl_atual = 1`!
5. **Auditoria e Reconciliação:** toda carga deve validar contagem de linhas e soma de valores-chave (*control totals*) entre Origem → Silver → Gold.

### 5.1 Contrato de qualidade e linhagem

- Preserve origem, instante de extração, instante de processamento, batch/run ID e watermark necessários para rastrear/reprocessar cada lote.
- Defina checagens por conjunto: unicidade, integridade referencial, valores permitidos, completude, freshness e reconciliação financeira/operacional.
- Diferencie dado ausente, desconhecido, não aplicável e inválido. Não transforme erro em valor padrão silenciosamente; registre regra, volume afetado e destino de quarentena.
- Faça reconciliação por janela, fonte e grão. Uma contagem total igual não prova que os registros e valores corretos chegaram.
- Trate correções tardias e reprocessamentos como parte do contrato: watermark precisa permitir retomada sem perda nem duplicação, com política para updates/deletes da origem.
- Alerte por atraso, falha e anomalia com owner e runbook; não envie toda linha inválida para logs sem redaction de dados sensíveis.

### 5.2 Aceitação orientada ao uso

Antes de publicar um Data Mart ou indicador, valide com usuários responsáveis:

1. Pergunta de negócio, definição do indicador e nível de detalhe esperado.
2. Valores reconciliados com a fonte e casos de borda conhecidos.
3. Freshness, histórico, filtros, fuso horário e tratamento de late-arriving data.
4. Permissões (incluindo RLS/OLS quando aplicável), classificação e proteção de PII.
5. Responsável por alertas, mudanças de definição, descontinuação e comunicação.
