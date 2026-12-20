# Gil DBA Skill

**Engenharia de dados com rigor de produção.** Uma skill para agentes de IA que precisam modelar, escrever, revisar e diagnosticar SQL — de OLTP e tuning a BI, confiabilidade e recuperação.

[![Latest Release](https://img.shields.io/github/v/release/gdspeixoto/gil-dba-skill?display_name=tag&style=flat-square)](https://github.com/gdspeixoto/gil-dba-skill/releases/latest)
[![License](https://img.shields.io/github/license/gdspeixoto/gil-dba-skill?style=flat-square)](LICENSE)
[![Agent Skills](https://img.shields.io/badge/format-Agent%20Skills-1769aa?style=flat-square)](https://agentskills.io/)

O agente trabalha com **evidências antes de prescrições**, explicita a engine e a versão, separa fatos de hipóteses e considera risco, compatibilidade, segurança e rollback. O conteúdo é carregado progressivamente: `SKILL.md` direciona cada demanda aos manuais específicos em `references/`.

> Esta skill oferece orientação técnica. Ela não substitui documentação oficial, validação no ambiente real, revisão de DBA nem autorização operacional.

## Instalação

### Vários agentes — recomendado

O CLI da comunidade Agent Skills instala a skill no agente escolhido e mantém os arquivos relacionados:

```bash
npx skills add gdspeixoto/gil-dba-skill --skill gil-dba-skill
```

O comando apresenta as opções de agentes suportadas pela versão atual do CLI. Consulte a [lista de agentes e diretórios](https://github.com/vercel-labs/skills/blob/main/docs/agents.md).

### OpenClaw

```bash
openclaw skills install git:gdspeixoto/gil-dba-skill@v2.1.0
```

Para instalar uma versão posterior, substitua `v2.1.0` pela tag desejada. Depois, verifique a skill com `openclaw skills list` e inicie uma nova sessão, se necessário.

### Instalação manual

Clone o repositório e copie **a pasta completa**, preservando `SKILL.md` e `references/` no mesmo nível:

```bash
git clone https://github.com/gdspeixoto/gil-dba-skill.git
```

Use o diretório de skills configurado pelo seu agente. Alguns caminhos convencionais:

| Agente | Diretório comum |
| --- | --- |
| Claude Code | `.claude/skills/gil-dba-skill/` |
| Codex | `.agents/skills/gil-dba-skill/` |
| Cursor | `.cursor/skills/gil-dba-skill/` |
| OpenClaw | `skills/gil-dba-skill/` no workspace ou `~/.openclaw/skills/gil-dba-skill/` |

O **OpenBot** pode usar um diretório de skills próprio por workspace/agente: instale a pasta completa no caminho configurado para o agente e confirme que `SKILL.md` está na raiz da pasta da skill. Em outros produtos, siga o caminho de descoberta documentado pelo provedor ou use o CLI de Agent Skills.

## Uso

Depois de instalar, inicie ou recarregue a sessão do agente e peça a tarefa normalmente. Para chamar a skill explicitamente, use o mecanismo de invocação do seu agente.

Exemplos:

- “Revise esta migration PostgreSQL para reduzir lock e risco de downtime; considere PostgreSQL 16.”
- “Analise este plano real do SQL Server e separe evidências de hipóteses.”
- “Revise o modelo OLTP, os relacionamentos, as constraints e os índices de FK.”
- “Desenhe um backfill idempotente em lotes com checkpoints, limites de lag e rollback.”
- “Investigue se o gargalo é CPU, I/O, bloqueio ou pool de conexões — sem alterar produção.”

## Escopo

| Referência | Conteúdo |
| --- | --- |
| [`01 — Modelagem OLTP`](references/01-relacionamentos-e-modelagem.md) | Relacionamentos, integridade, cardinalidade, chaves e herança |
| [`02 — T-SQL`](references/02-tsql-fundamentos-itzik.md) | Semântica SQL, NULL, conjuntos, janelas, CTEs e T-SQL |
| [`03 — SQL Server`](references/03-sql-server-high-performance.md) | Planos, estatísticas, Query Store, waits, memória e TempDB |
| [`04 — BI e Data Warehouse`](references/04-bi-e-data-warehousing.md) | Modelagem dimensional, fatos, dimensões, SCD e ETL/ELT |
| [`05 — SSAS e Power BI`](references/05-tabular-ssas-vertipaq-dax.md) | Tabular, VertiPaq, DAX, refresh e segurança semântica |
| [`06 — PostgreSQL e MySQL/MariaDB`](references/06-postgresql-e-mariadb-internals.md) | MVCC, vacuum, WAL, InnoDB, locks e DDL |
| [`07 — Segurança, migração e DR`](references/07-zero-downtime-seguranca-runbooks.md) | Expand & Contract, LGPD, RPO/RTO, backup e incidentes |
| [`08 — Arquitetura e internals`](references/08-arquitetura-internals-distribuidos.md) | B-Tree/LSM, transações, consistência, replicação e particionamento |
| [`09 — Performance e indexação`](references/09-sql-performance-indexacao.md) | Planos, estatísticas, índices e protocolo de tuning |
| [`10 — SQL e code review`](references/10-sql-antipatterns-e-code-review.md) | Antipatterns, concorrência, idempotência e checklist de revisão |
| [`11 — DBRE e confiabilidade`](references/11-dbre-confiabilidade-capacidade.md) | SLI/SLO, observabilidade, pooling, capacidade e HA/DR |
| [`12 — Bibliografia e fontes`](references/12-bibliografia-e-fontes.md) | Livros, documentação oficial e trilha de aprendizado |

## Princípios de trabalho

- **Plano e métricas antes de tuning:** sem evidência, a causa é hipótese — não diagnóstico.
- **Engine e versão explícitas:** sintaxe, locks e garantias não são intercambiáveis entre SGBDs.
- **Integridade no banco:** use constraints para invariantes que o SGBD pode garantir.
- **Compatibilidade durante deploy:** projete migrations para coexistência entre versões da aplicação.
- **Menor privilégio e dados protegidos:** não exponha credenciais nem PII em prompts, logs ou commits.
- **Recuperação demonstrada:** backup só é considerado recuperável depois de restore validado.
- **Mudança segura:** identifique impacto, condição de aborto, validação e rollback antes de executar.

## Segurança

Esta skill contém orientação e exemplos, não credenciais ou conexão automática a bancos. Trate SQL gerado pelo agente como proposta a revisar. Em especial:

- não execute DDL/DML destrutivo em produção sem aprovação, alvo inequívoco e plano de recuperação;
- use dados mascarados em exemplos, logs, prompts e ambientes não produtivos;
- confira a versão e a documentação oficial antes de usar opções de DDL online, hints ou comandos de manutenção;
- não compartilhe arquivos PDF de livros, dados de clientes ou segredos em issues e pull requests.

Consulte [`SECURITY.md`](SECURITY.md) para reportar vulnerabilidades. Para contribuir, veja [`CONTRIBUTING.md`](CONTRIBUTING.md).

## Contribuição

Issues e pull requests são bem-vindos. Para alterações em SQL ou recomendações de engine, informe versão, premissas, impacto operacional e forma de validação. Mantenha exemplos seguros, documentação rastreável e commits no padrão **Conventional Commits**.

Leia o [guia de contribuição](CONTRIBUTING.md) antes de abrir um pull request.

## Release e licença

- Versão atual: [v2.1.0](https://github.com/gdspeixoto/gil-dba-skill/releases/tag/v2.1.0)
- Licença: [Apache License 2.0](LICENSE)
