# 09 — SQL Performance, Planos e Indexação Multiengine

Este manual define um processo repetível para desempenho de consultas. A meta é explicar o custo observado e testar a menor mudança que resolve o gargalo, preservando semântica e concorrência.

## 1. Pacote mínimo de evidências

Antes de diagnosticar, solicite ou capture:

1. Engine, versão, edição, compatibilidade, SO/serviço gerenciado e topologia.
2. SQL parametrizado exato, parâmetros representativos (com tipos), frequência e objetivo de latência.
3. Plano real e estimado, avisos, linhas estimadas/observadas e operador caro.
4. Volume/cardinalidade, distribuição/skew, tamanho de tabelas/índices e estatísticas.
5. Métricas de elapsed time, CPU, leituras lógicas/físicas, spills, memória, waits e concorrência.
6. Mudanças recentes: deploy, estatística, schema, índice, parâmetro, storage ou tráfego.
7. Reprodutibilidade: cache frio/quente quando relevante, repetição, concorrência e baseline.

Não publique SQL com parâmetros ou resultados que exponham segredos/PII. Mascarar valores não pode destruir a distribuição que causa o plano ruim; use dados sintéticos com distribuição equivalente quando possível.

## 2. Medir sem confundir os sinais

- **Latência de cauda (p95/p99)** pode revelar bloqueios, spills e skew mesmo com média boa.
- Separe tempo percebido pela aplicação (inclui fila no pool, rede e retries) do tempo de execução no banco. Correlacione trace/request, espera por conexão, waits e duração da query antes de atribuir toda a latência ao SQL.
- **CPU** indica trabalho de processamento; **logical reads** aproximam páginas examinadas via cache; **physical reads** dependem também de cache e storage.
- **Elapsed time** inclui espera; uma query com baixa CPU e tempo alto pode estar bloqueada ou aguardando recurso.
- Compare métricas por execução e por intervalo. Totais históricos podem esconder uma query rara porém crítica ou uma query frequente de custo moderado.
- Use baseline comparável com mesmos parâmetros, cache, concorrência e versão. Mudança só é melhora quando mantém resultado correto e não desloca custo para escrita/armazenamento.

## 3. Leitura de plano

1. Comece no maior desvio entre cardinalidade estimada e real; procure onde a estimativa se tornou errada.
2. Inspecione scans, seeks, joins, sorts, agregações, lookups, filtros residuais, spills e paralelismo. Um scan pode ser ótimo para tabela pequena ou grande fração das linhas.
3. Procure conversões implícitas, funções sobre colunas filtradas, predicados não SARGable, expressões com seletividade desconhecida e predicados aplicados tarde.
4. Compare estimativa/real por operador e por ramo; não se prenda ao percentual de custo estimado como se fosse medição.
5. Investigue memory grant, spill para temp storage, filas de execução, bloqueios e parâmetros que mudam o plano.
6. Confirme se estatísticas, histogramas, amostragem e correlação entre colunas explicam a cardinalidade. Histograma simples não modela toda correlação.
7. Avalie o custo de todos os operadores no contexto da query inteira e do workload concorrente.

### Ferramentas por engine

- PostgreSQL: `EXPLAIN (ANALYZE, BUFFERS, VERBOSE, SETTINGS)` em ambiente/controlado; `ANALYZE` executa a query e pode ter efeitos, custo e locks. Não rode indiscriminadamente escrita com `ANALYZE`.
- MySQL 8+/MariaDB (conforme versão): `EXPLAIN`, `EXPLAIN ANALYZE` quando disponível e compatível; confirme se executa a instrução e use ambiente seguro.
- SQL Server: plano de execução real + `SET STATISTICS IO, TIME ON`; Query Store e DMVs para histórico/concorrência. Não limpe cache global em produção para “testar”.
- Oracle/outras engines: use plano/runtime statistics e catálogo oficiais da versão. Não traduza operador por nome sem verificar semântica.

## 4. Desenho de índices

### B-Tree e ordem de chaves

- Parta de predicados, joins, ordenação e projeção observados; indexe padrões de acesso, não toda coluna “importante”.
- Em índice composto, ordene chaves considerando igualdade, range, seletividade, ordenação, distribuição e queries que usam prefixos; não aplique regra universal de “mais seletiva primeiro”.
- Colunas de range normalmente limitam uso de chaves posteriores para busca, embora possam contribuir para cobertura/ordenação; valide no plano da engine.
- Diferencie chave de índice e colunas incluídas. Cobertura reduz lookup potencial, mas aumenta tamanho, cache e custo de escrita.
- Filtro parcial/filtered index pode reduzir tamanho quando predicado é estável, seguro e reconhecido pelo otimizador.
- Índice único é uma constraint de integridade, não apenas otimização; trate NULL, collation e semântica de unicidade segundo a engine.
- Avalie prefix compression, fill factor e page split somente com evidência; alterar fill factor não “cura fragmentação” automaticamente.

### Índices por workload

- **Hash:** pode favorecer igualdade; limites para range/ordenação e durabilidade variam por engine.
- **GIN/GiST/BRIN:** PostgreSQL para famílias específicas (JSONB, texto, geometria, dados ordenados por correlação); escolha operator class e query compatíveis.
- **Columnstore:** favorece análises por colunas e compressão em cenários adequados; pode penalizar pequenas mutações/latência OLTP.
- **Full-text/spatial:** use semântica e manutenção especializadas; não substituem índice relacional genérico.
- **LSM secondary indexes:** considere amplificação e compaction, não apenas custo do lookup.

### Over-indexing e remoção

- Cada índice extra aumenta armazenamento, buffer pressure, logging, replicação e custo de `INSERT`/`UPDATE`/`DELETE`.
- Não remova índice só porque métricas de uso começam após restart ou não cobrem janela sazonal; verifique constraints, hints, foreign keys e workloads batch.
- Antes de remover, capture dependências, baseline, plano e janela representativa; prefira hipótese reversível/canary quando suportado.

## 5. SARGability e reescrita segura

- Evite função/conversão na coluna indexada no predicado; prefira limites equivalentes e conversão do parâmetro para o tipo da coluna.
- Datas: use intervalos semiabertos (`>= início AND < próximo_intervalo`) em vez de função de truncamento na coluna, considerando fuso e precisão.
- Não troque `OR` por `UNION ALL` sem provar que os ramos são disjuntos ou deduplicar explicitamente.
- Não substitua `NOT IN` por `NOT EXISTS` sem raciocinar sobre `NULL`; semântica de três valores importa.
- Evite `SELECT *` em workloads críticos: colunas não necessárias ampliam I/O, rede, memória, lookups e coupling.
- Paginação profunda com `OFFSET` pode descartar muitas linhas; keyset pagination pode ajudar se a ordenação é determinística, indexada e inclui chave tie-breaker.
- `LIKE '%texto%'` não é busca B-Tree prefixada. Avalie full-text/trigram/search engine e requisitos de ranking/linguagem.
- CTE não significa materialização nem execução única universalmente; verifique comportamento e plano da versão.
- Use `UNION ALL` quando duplicatas não precisam ser eliminadas. `UNION` adiciona deduplicação (sort/hash), mas a semântica exigida tem prioridade.

## 6. Estatística, cache e plano

- Atualização de estatística tem custo e pode mudar planos. Meça stale stats, amostragem, skew e efeito em parâmetros representativos.
- Parameter sniffing/plan sensitivity não é automaticamente defeito: um plano compartilhado pode servir bem uma distribuição. Demonstre skew e regressão.
- Opções como recompilation, plan forcing, hints, optimize-for, dynamic SQL ou query store são mitigação específica, não primeira resposta genérica.
- Cache eviction e compilação também custam CPU. Não force cache frio global em produção.
- Ao forçar plano, registre motivo, escopo, expiração, monitoramento e condição para remover o force.

## 7. Protocolo de experimento

```text
Hipótese → métrica-alvo → baseline → mudança mínima → plano novo
→ teste correto/concorrente → comparação → decisão → rollback
```

Para cada alternativa, reporte: query e parâmetros mascarados, plano/engine, elapsed/CPU/reads, p95/p99 se disponível, tamanho/custo do índice, writes impactados, concorrência e resultado funcional. Não declare melhoria com uma única execução isolada.

## Fontes de aprofundamento

- Markus Winand, *SQL Performance Explained* e **Use The Index, Luke!**.
- Itzik Ben-Gan, *T-SQL Fundamentals*; Benjamin Nevarez, *High Performance SQL Server*.
- Henrietta Dombrovskaya, Boris Novikov e Anna Bailliekova, *PostgreSQL Query Optimization*.
- Silvia Botros e Jeremy Tinley, *High Performance MySQL*.
- Documentação oficial da engine/versão para planos, índices e estatísticas.
