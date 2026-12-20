# 11 — DBRE, Confiabilidade, Observabilidade e Capacidade

DBRE transforma operação repetitiva e arriscada em sistemas observáveis, automatizados e reversíveis. O objetivo é reduzir risco de mudança e tempo de recuperação, não apenas manter dashboards verdes.

## 1. SLI, SLO e error budget

- Defina SLIs centrados no usuário: disponibilidade de operações críticas, latência p95/p99, taxa de erro, freshness de dados e sucesso de workflows.
- Diferencie **SLO** (alvo interno), **SLA** (compromisso externo) e métrica de saúde do componente.
- Fatias por endpoint, tenant, região, classe de query e dependência; uma média global pode ocultar falha localizada.
- Defina janela, método de agregação, exclusões e fonte de verdade antes de alertar.
- Error budget orienta velocidade/risco de mudanças; não substitui análise de segurança nem autoriza operação destrutiva.
- Não confunda “database up” com sucesso funcional: conexões aceitas podem coexistir com queries travadas, lag ou dados atrasados.

## 2. Observabilidade útil

Correlacione três camadas:

1. **Métricas:** QPS, p95/p99, erros/timeouts, conexões, CPU, memória, IOPS/latência, cache, filas, locks, deadlocks, log/WAL, replication lag, bloat/fragmentação, jobs e freshness.
2. **Logs/eventos:** deploys, failover, autovacuum, checkpoints, crescimento de arquivos, backup, erro de aplicação e alteração de configuração.
3. **Traces/perfis:** request → serviço → pool → query, com query fingerprint e atributos seguros; nunca usar PII/segredo como label de alta cardinalidade.

Requisitos:

- Defina owner, unidade, retenção, cardinalidade, limiar, ação do alerta e runbook vinculado.
- Use alerta de sintoma/impacto antes de alertar cada causa possível; reduza ruído e alert fatigue.
- Evite labels com SQL completo, valores de parâmetro, IDs de usuário ou IDs de request ilimitados.
- Colete queries lentas com amostragem e política de redaction. A captura de plano/SQL também é dado sensível.
- Centralize timestamps em UTC e registre versão de app/engine e mudança correlacionada.

## 3. Conexões e pooling

- Configure limites para app, workers, jobs, migrações e administração; reserve capacidade para break-glass.
- Pooling reduz custo de conexão, mas não elimina saturação. Meça pool wait, conexões ativas/idle, tempo emprestado e transações longas.
- No PgBouncer, escolha modo session/transaction/statement pelo comportamento exigido; valide prepared statements, advisory locks, temp tables e estado de sessão.
- No ProxySQL e equivalentes, verifique routing, health checks, failover, lag, transaction stickiness e regras de read/write.
- Dimensione conexões com capacidade da engine, memória por sessão, paralelismo e concorrência; conexão demais pode piorar CPU e scheduler.
- Defina timeout de conexão, acquire, query e transação de forma coerente ponta-a-ponta; não aumente todos os timeouts para esconder lentidão.

## 4. Capacidade e crescimento

Faça previsão usando medidas:

- Crescimento de dados, índices, WAL/binlog, backups, snapshots, retenção e temporários.
- Tendência de QPS, concorrência, tamanho de transação, picos sazonais e distribuição por tenant.
- Headroom de CPU, memória, IOPS, throughput, conexões, log e lag de réplica.
- Crescimento de índices e buffer pool; write amplification, compaction, vacuum e rebuilds.
- Custos e limites de storage/cloud; tempo para escalar, provisionar e restaurar.

Planeje quando a projeção cruza o limite operacional com antecedência suficiente para mudança segura. Use teste com workload e curva de carga; extrapolação linear é hipótese se o padrão de acesso muda.

### Saúde por engine (exemplos)

- **PostgreSQL:** transações velhas, `xmin`, vacuum/analyze, dead tuples, slots de replicação, WAL/archive, checkpoints, wraparound e crescimento de índices.
- **SQL Server:** waits, Query Store, log reuse, autogrowth, TempDB, memory grants, AG send/redo queue, jobs, estatísticas e espaço.
- **MySQL/MariaDB:** buffer pool, history list/undo, purge, redo/binlog, metadata locks, replication lag, thread/connections, flush e estado de backup.

Estes são pontos de investigação, não afirmações de falha. Consulte catálogo/DMVs da versão e interprete valores conforme engine.

## 5. HA, DR e teste de falha

- HA reduz tempo de failover; backup/PITR recupera corrupção, exclusão e desastre. Planeje ambos.
- Registre runbook de failover, autoridade de decisão, fencing, DNS/connection pools, capacidade do destino e comportamento do app.
- Teste falha de primário, perda de zona/região, atraso, promoção de réplica, retorno/failback e recuperação de backup em ambiente isolado.
- Meça RPO/RTO observados, não apenas declarados. Inclua detecção, aprovação, provisionamento, replay, validação e retorno de tráfego.
- Não promova réplica sem avaliar lag e risco de perda. Não declare sucesso até validar integridade e operações de ponta a ponta.
- Revisite dependências: KMS/chaves, IAM, DNS, certificados, secrets, infraestrutura, rotas e observabilidade.

## 6. Runbook e incidentes

Um runbook acionável inclui:

- Sintoma, escopo e severidade; owner e canais de escalonamento.
- Primeiras consultas read-only e como guardar evidência com segurança.
- Hipóteses/ramificações por sinal (CPU, locks, I/O, conexões, log, réplica).
- Mitigações permitidas, pré-condição, blast radius, aprovação e condição de parada.
- Como verificar efeito, reverter mitigação e validar a aplicação.
- Links para dashboards, query templates e comandos da versão alvo.
- Pós-incidente: linha do tempo, causa contribuinte, detecção, recuperação e ação preventiva com owner/prazo.

Durante incidente, priorize impacto e evidência. Evite `KILL`, failover, clear cache, rebuild, vacuum agressivo ou aumento de configuração como reflexo automático.

## 7. Automação e guardrails

- Automatize tarefas repetitivas com idempotência, dry-run, limites, logs redigidos e estado observável.
- Separe identidade read-only, migration e administração; use credenciais temporárias/rotacionáveis e auditoria.
- CI de schema deve validar migrations em banco temporário, upgrade a partir de versão suportada, compatibilidade e tempo/locks estimados.
- Automatize restore drills, validação de backup, expiração segura e verificação de integridade.
- Use canary/feature flags e controle de taxa para migrações/backfills.
- Toda automação mutável precisa de allowlist de alvo, timeout, limite de linhas/tempo e mecanismo de interrupção. Fail closed em alvo ambíguo.

## 8. Métricas de melhoria

Considere acompanhar: incidentes e recorrência, MTTA/MTTR, taxa de mudanças com rollback, sucesso de restore drill, lag, disponibilidade por operação, SLO/error budget, custo por workload e toil automatizado. Defina janela e contexto; não use métrica isolada para premiar comportamento que transfere risco para outra equipe.

## Fontes de aprofundamento

- Laine Campbell e Charity Majors, *Database Reliability Engineering*.
- Craig S. Mullins, *Database Administration: The Complete Guide to DBA Practices and Procedures*.
- SRE Workbook/Google SRE para SLI/SLO/error budgets (adaptando ao domínio de dados).
- Documentação oficial de pooling, métricas, HA, backup e recuperação da plataforma usada.
