# 08 — Arquitetura de Dados, Internals e Sistemas Distribuídos

Use este manual ao discutir escolhas de armazenamento, consistência, replicação, particionamento, transações distribuídas ou comportamento interno de um SGBD. Os nomes de algoritmos são modelos mentais: valide sempre a implementação e a versão concretas.

## 1. Comece pelos requisitos e pelos trade-offs

Antes de escolher uma tecnologia ou arquitetura, registre:

- **Workload:** OLTP, OLAP, time-series, busca, chave-valor, grafo ou combinação; leituras/escritas por segundo e tamanho típico.
- **Semântica:** latência de leitura/escrita, ordenação, unicidade, consistência imediata ou eventual, transações multi-linha e requisitos de auditoria.
- **Topologia:** região única ou multi-região, primário/réplicas, failover, conectividade intermitente e limites de rede.
- **Operação:** capacidade da equipe, janela de manutenção, recuperação, custo, crescimento e ferramenta de backup/restore.
- **Restrições:** versão/edição, compatibilidade da aplicação, requisitos regulatórios, residência e retenção de dados.

Não escolha banco por benchmark isolado. Exija workload representativo, distribuição de dados, concorrência, latência de cauda, durabilidade e custo operacional.

### Confiabilidade, escala e manutenibilidade

- Descreva carga por operações e distribuição (por exemplo, leituras/escritas por segundo, tamanho e skew), não apenas “muitos usuários”.
- Acompanhe percentis de latência (`p50`, `p95`, `p99`) e taxa de erro; média pode esconder caudas que violam o SLO.
- Separe falhas de hardware, software e humanas. Réplica protege de algumas falhas de nó; não impede erro lógico replicado ou comando destrutivo.
- Considere operabilidade e evolutividade como requisitos de arquitetura: deploy, migração, backup, observabilidade, troubleshooting e retirada de componentes.

## 2. B-Tree, LSM e estrutura de armazenamento

| Estrutura | Tendência | Custos/risco a investigar |
| --- | --- | --- |
| **B-Tree/B+Tree** | Busca ordenada e range scan eficientes; comum em índices OLTP. | Escrita aleatória, page split, cache misses, fragmentação e manutenção. Comportamento depende de fill factor, clustering e engine. |
| **LSM-tree** | Escritas inicialmente sequenciais em memtables/WAL e posterior compaction; comum em engines write-optimized. | Write/read amplification, espaço temporário de compaction, tombstones, latência de cauda e configuração de níveis. |
| **Heap/organização não clustered** | Linhas não precisam seguir a chave de um índice. | Lookup adicional, forwarding/fragmentação em algumas engines e custo para reconstruir acesso. |

Não conclua que LSM “é melhor para escrita” ou B-Tree “é melhor para leitura” sem medir: compaction, cache, distribuição, concorrência e configuração alteram o resultado.

### Páginas, buffer pool e WAL

- Páginas são unidades de I/O/cache; alterações podem tocar dados, índices, mapas de alocação e log.
- **WAL/redo log** dá durabilidade e recuperação; não é backup. Investigue retenção, checkpoint, fsync, archive e espaço.
- Distingua **redo** (reaplicar alterações duráveis) de **undo/MVCC cleanup** (reverter/ocultar versões), conforme a engine.
- Uma transação longa pode reter versões, log, locks ou undo e atrasar vacuum/replicação. Ache a causa antes de encerrar sessão.
- Avalie buffer pool/cache hit junto com I/O físico, leituras lógicas, latência de storage e working set; um hit ratio alto não prova saúde.
- Faça sizing considerando hot set e concorrência. Não prescreva “mais memória” sem evidência de pressão e benefício esperado.

## 3. Transações, isolamento e anomalias

Explique o que o nível de isolamento garante na engine alvo; o nome do nível não é uma promessa universal.

| Anomalia | Exemplo simplificado | Pergunta de diagnóstico |
| --- | --- | --- |
| Dirty read | Ler valor não confirmado que depois sofre rollback. | O nível permite ler dados não confirmados? |
| Non-repeatable read | A mesma linha muda entre leituras na transação. | A engine usa snapshot ou locks para essa operação? |
| Phantom | Uma segunda consulta retorna novas linhas que satisfazem o predicado. | Há predicate/range locking, snapshot ou serialização? |
| Lost update | Uma gravação sobrescreve uma alteração concorrente. | A atualização é condicional/atômica ou verifica versão? |
| Write skew | Duas transações leem a mesma regra e alteram linhas diferentes, violando-a em conjunto. | A regra exige serialização, lock explícito ou constraint? |

Práticas:

1. Mantenha transações pequenas e sem chamadas de rede/usuário no meio.
2. Defina ordem consistente de aquisição de locks; trate deadlock como sinal do padrão de concorrência, não apenas como motivo para retry.
3. Faça retry somente de falhas transitórias identificadas, com limite, backoff/jitter e operação idempotente.
4. Use constraints/atomic updates para invariantes simples; não implemente integridade somente com “SELECT e depois INSERT”.
5. Documente isolamento efetivo, timeout, retry e comportamento da aplicação em cada transação crítica.

## 4. Replicação, consenso e consistência

- Diferencie **replicação síncrona** (maior proteção de durabilidade/consistência, custo de latência/disponibilidade) de **assíncrona** (menor latência, possibilidade de lag e perda de transações recentes no failover).
- Diferencie replicação física/lógica, CDC, read replica e backup; não são substitutos entre si.
- “A réplica está saudável” exige medir lag por tempo e/ou posição (LSN/GTID), atraso de apply, filas, capacidade e possibilidade de promoção.
- Leia após escrita em réplica pode devolver estado antigo; use leitura no primário, session stickiness ou mecanismo de read-your-writes conforme requisito.
- Em failover, verifique fencing/STONITH, eleição de primário único, split brain, DNS/pooling, transações em curso e reconciliação. Não promova duas cópias autoritativas.
- Consenso distribui decisão/ordem sob falhas; quorum e partição de rede têm consequências. Não afirme que uma arquitetura oferece consistência linearizável sem comprovar protocolo e caminho real das leituras/escritas.
- Para multi-região, explicite conflitos, ordenação causal, relógios, resolução e política de escrita concorrente.

## 5. Particionamento e sharding

### Particionamento local

- Defina chave pela distribuição, filtros predominantes, retenção e pruning; avalie skew e custo de mover partições.
- Garanta que constraints globais/unicidade sejam realmente suportadas no desenho escolhido.
- Limite o número de partições com base em planejamento, catálogo, manutenção e versão; milhares não são automaticamente melhores.
- Planeje criação futura, partição “catch-all”, janela de retenção, detach/drop, índices locais/globais e tratamento de dados atrasados.

### Sharding horizontal

Só introduza quando escala vertical, índices, queries, arquivamento e réplicas não atenderem ao requisito medido.

- Escolha shard key de alta cardinalidade e distribuição equilibrada, alinhada aos acessos dominantes.
- Declare quais consultas se tornam scatter-gather e como funcionarão joins, agregações, IDs, transações e migrações entre shards.
- Projete rebalanceamento, resharding, recuperação e observabilidade antes de operar em escala.
- Não prometa transação global barata: atomicidade cross-shard depende da plataforma e pode impor latência, indisponibilidade ou complexidade.

## 6. Recuperação e integridade

- WAL/binlog e replicação ajudam recuperação/HA, mas não protegem por si sós de erro lógico replicado, credenciais comprometidas ou retenção inadequada.
- Verifique sequência completa: backup base consistente + logs/archivelogs/binlogs necessários + chaves/configurações + procedimento de restore.
- Proteja contra corrupção silenciosa com checksums e validação; monitore falha de archive, espaço, cadeia quebrada e janela PITR.
- Teste restauração em ambiente isolado, compare integridade e registre duração. Defina RPO/RTO com stakeholders, não por conveniência técnica.

## 7. Evolução de schema e formatos

Mudanças de schema afetam app, jobs, eventos, réplicas, ETL e consumers que podem atualizar em ritmos diferentes.

- Analise compatibilidade **forward** (código antigo lê/escreve após schema novo) e **backward** (código novo lê registros antigos), não só compilação do serviço atual.
- Prefira adicionar estrutura opcional → deploy de leitores/escritores compatíveis → backfill/verificação → mudança de leitura → remoção tardia da estrutura antiga.
- Para mensagens e eventos, documente versão, campos obrigatórios/opcionais, valores desconhecidos e estratégia de evolução. Não assuma que toda consumer ignora campos extras.
- Mantenha semântica de tipos: precisão/escala, timezone, enum, nullability e ordenação podem quebrar consumidores mesmo quando o formato serializado continua válido.
- Trate dual-write como risco de divergência; use transação local, outbox ou mecanismo de reconciliação conforme a arquitetura.

## 8. Restrições relacionais e invariantes

- Modele dependências funcionais e normalização para evitar anomalias de atualização, inserção e exclusão; desnormalização exige justificativa de workload e mecanismo de consistência.
- Use `PRIMARY KEY`, `UNIQUE`, `FOREIGN KEY` e `CHECK` para invariantes que o SGBD pode garantir, respeitando suporte/semântica da engine.
- Revise operações críticas com álgebra relacional e conjuntos; compare resultado correto antes de escolher plano ou reescrita.
- Separar consistência da aplicação e consistência do storage: integridade local não garante automaticamente atomicidade entre serviços/shards.

## 9. Checklist de arquitetura

- [ ] Requisitos de consistência, latência de cauda, durabilidade e disponibilidade estão explícitos?
- [ ] A escolha do engine/storage foi testada contra workload e distribuição representativos?
- [ ] Há desenho de failover com fencing, lag conhecido e teste de retorno?
- [ ] Retenção, partições, crescimento, backup, restore e PITR estão cobertos?
- [ ] Há plano para índices, migrações, dados quentes/frios, observabilidade e custos?
- [ ] Os trade-offs e modos de falha estão documentados para a aplicação?

## Fontes de aprofundamento

- Martin Kleppmann, *Designing Data-Intensive Applications*.
- Alex Petrov, *Database Internals*.
- Silberschatz, Korth e Sudarshan, *Database System Concepts*.
- CMU Database Group, cursos 15-445/645 e 15-721; consulte materiais e versões atuais.
- Documentação oficial de arquitetura/replicação da versão exata do SGBD em análise.
