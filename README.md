<p align="center">
  <img src="docs/assets/gil-banner.jpg" alt="Gil, mascote da skill, um mago de dados com um livro técnico aberto" width="100%">
</p>

<h1 align="center">🗄️ Gil DBA Skill</h1>

<p align="center">
  <strong>Engenharia de bancos de dados para agentes de IA — com evidências, contexto da engine e segurança de produção.</strong>
</p>

<p align="center">
  <a href="https://github.com/gdspeixoto/gil-dba-skill/releases/latest"><img src="https://img.shields.io/github/v/release/gdspeixoto/gil-dba-skill?display_name=tag&style=flat-square" alt="Latest release"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/gdspeixoto/gil-dba-skill?style=flat-square" alt="Apache License 2.0"></a>
  <a href="https://agentskills.io/"><img src="https://img.shields.io/badge/format-Agent%20Skills-1769aa?style=flat-square" alt="Agent Skills format"></a>
</p>

**Gil DBA Skill** é uma base de conhecimento progressiva para agentes que projetam, escrevem, revisam e diagnosticam SQL. Cobre bancos relacionais, desempenho, BI, segurança e confiabilidade — sem tratar engines diferentes como se fossem iguais.

> 🧭 **Em resumo:** evidência antes de prescrição; versão antes de sintaxe; impacto e rollback antes de mudança.

| Comece por | |
| --- | --- |
| [Instalar](#instalação) | [Experimentar](#experimente) |
| [Cobertura](#base-de-conhecimento) | [Segurança](#segurança-e-limitações) |
| [Contribuir](CONTRIBUTING.md) | [Reportar vulnerabilidade](SECURITY.md) |

## ✨ Por que usar

| Necessidade | Como a skill orienta o agente |
| --- | --- |
| Projetar schema e relacionamentos | Explicita cardinalidade, constraints, chaves, nulabilidade e consequências para a aplicação. |
| Diagnosticar lentidão | Pede plano real, parâmetros, métricas, waits, estatísticas e contexto antes de atribuir causa ou recomendar índice. |
| Evoluir bancos em produção | Considera compatibilidade entre versões, locking, backfill, replicação, observabilidade e rollback. |
| Operar dados com confiabilidade | Inclui SLOs, capacidade, pooling, backup/restore, DR, segurança e resposta a incidentes. |
| Trabalhar em mais de uma engine | Direciona a referências específicas para T-SQL, SQL Server, PostgreSQL, MariaDB/MySQL e SSAS/Power BI. |

## 📦 Instalação

### Claude Code, Codex, Cursor, OpenCode e outros agentes

Use o CLI de Agent Skills para escolher um agente e instalar os arquivos no diretório apropriado:

```bash
npx skills add gdspeixoto/gil-dba-skill --skill gil-dba-skill
```

O conjunto de agentes suportados varia conforme a versão do CLI. Consulte a [matriz atual de agentes e diretórios](https://github.com/vercel-labs/skills/blob/main/docs/agents.md). Para direcionar a instalação a um agente específico, siga a opção `--agent` documentada pelo CLI.

### OpenClaw

Instale uma versão publicada:

```bash
  openclaw skills install git:gdspeixoto/gil-dba-skill@v2.2.0
```

Após instalar, confirme a descoberta com `openclaw skills list` e inicie uma nova sessão se a skill não aparecer imediatamente.

### OpenBot

O diretório de descoberta pode depender do workspace e da configuração do agente. Clone o repositório e copie a pasta completa para o diretório de skills configurado no OpenBot:

```bash
git clone https://github.com/gdspeixoto/gil-dba-skill.git
```

Preserve esta estrutura: `SKILL.md` na raiz da pasta `gil-dba-skill/` e `references/` no mesmo nível. Configure o agente para carregar `gil-dba-skill` e atualize/recarregue a sessão após a instalação.

### Instalação manual em outros provedores

Use o diretório de skills documentado pelo agente. Estes são caminhos comuns, não uma lista exaustiva:

| Agente | Caminho de projeto comum |
| --- | --- |
| Claude Code | `.claude/skills/gil-dba-skill/` |
| Codex | `.agents/skills/gil-dba-skill/` |
| Cursor | `.cursor/skills/gil-dba-skill/` |
| OpenClaw | `skills/gil-dba-skill/` no workspace ou `~/.openclaw/skills/gil-dba-skill/` |

Agentes compatíveis com o formato aberto [Agent Skills](https://agentskills.io/) podem usar a skill se descobrirem `SKILL.md` e permitirem referências relativas. O mecanismo de instalação e atualização continua sendo específico de cada provedor.

### Atualizar ou remover

Se instalou pelo CLI, confira os comandos disponíveis na versão instalada:

```bash
npx skills update
npx skills list
```

Para uma instalação manual baseada em clone, entre no repositório e execute `git pull`; para uma cópia local, substitua a pasta pelos arquivos da versão desejada. A remoção deve seguir o mecanismo do provedor para não apagar arquivos de projeto compartilhados.

## 🧪 Experimente

Após instalar, inicie ou recarregue a sessão do agente. Peça a tarefa com engine, versão e evidências disponíveis:

> “Revise esta migration PostgreSQL 16 para reduzir risco de lock e downtime. Classifique as operações, proponha validações e rollback.”

> “Analise este plano real do SQL Server 2022. Separe fatos de hipóteses e indique quais métricas faltam antes de recomendar índices.”

> “Revise este schema OLTP: cardinalidades, FKs, unicidade, soft delete e impacto de concorrência.”

> “Investigue a latência alta sem alterar o banco. Diferencie tempo no pool, espera por lock, CPU e I/O.”

## ⚙️ Como funciona

O `SKILL.md` funciona como índice curto. O agente deve carregar apenas as referências relevantes para a tarefa, evitando gastar contexto com domínios que não se aplicam.

```mermaid
flowchart LR
    A[Demanda e evidências] --> B[SKILL.md<br/>classificação e roteamento]
    B --> C[Referências<br/>por engine e domínio]
    C --> D[Análise<br/>fatos, hipóteses e riscos]
    D --> E[Recomendação<br/>validação e rollback]
```

O resultado deve deixar claros engine/versão, evidências, lacunas, risco, proposta, validação e rollback. A skill orienta o agente; não executa comandos nem conecta a bancos por conta própria.

## 📚 Base de conhecimento

| Referência | Assuntos |
| --- | --- |
| [`01 — Modelagem OLTP`](references/modelagem/01-relacionamentos-e-modelagem.md) | Relacionamentos, integridade, cardinalidade, chaves e herança |
| [`02 — T-SQL`](references/sql/02-tsql-fundamentos-itzik.md) | Semântica SQL, `NULL`, conjuntos, funções de janela, CTEs e T-SQL |
| [`03 — SQL Server`](references/sql/03-sql-server-high-performance.md) | Planos, estatísticas, Query Store, waits, memória, TempDB e paralelismo |
| [`04 — BI e Data Warehouse`](references/bi/04-bi-e-data-warehousing.md) | Arquitetura de BI, modelagem dimensional, fatos, dimensões, SCD e ETL/ELT |
| [`05 — SSAS e Power BI`](references/bi/05-tabular-ssas-vertipaq-dax.md) | Tabular, VertiPaq, DAX, refresh e segurança semântica |
| [`06 — PostgreSQL e MySQL/MariaDB`](references/sgbds/06-postgresql-e-mariadb-internals.md) | MVCC, vacuum, WAL, InnoDB, locks, índices e DDL |
| [`07 — Segurança, migrations e DR`](references/operacoes/07-zero-downtime-seguranca-runbooks.md) | Expand & Contract, LGPD, RPO/RTO, backup e incidentes |
| [`08 — Arquitetura e internals`](references/arquitetura/08-arquitetura-internals-distribuidos.md) | B-Tree/LSM, transações, consistência, replicação e particionamento |
| [`09 — Performance e indexação`](references/sql/09-sql-performance-indexacao.md) | Planos, estatísticas, índices e protocolo de tuning |
| [`10 — SQL e code review`](references/sql/10-sql-antipatterns-e-code-review.md) | Antipatterns, concorrência, idempotência e revisão |
| [`11 — DBRE e confiabilidade`](references/operacoes/11-dbre-confiabilidade-capacidade.md) | SLI/SLO, observabilidade, pooling, capacidade e HA/DR |
| [`12 — Bibliografia e fontes`](references/fontes/12-bibliografia-e-fontes.md) | Livros, documentação oficial e trilha de aprendizado |

### 🗂️ Estrutura dos manuais

```text
references/
├── arquitetura/    # internals e sistemas distribuídos
├── bi/             # DW, BI, SSAS e Power BI
├── fontes/         # bibliografia e fontes primárias
├── modelagem/      # modelagem relacional e OLTP
├── operacoes/      # DBRE, segurança, migrations, DR e incidentes
├── sgbds/          # internals específicos dos bancos
└── sql/            # T-SQL, tuning e revisão de SQL
```

## 📖 Das fontes aos manuais

Os livros orientam a elaboração dos manuais, mas a skill não é um fine-tuning do modelo nem um leitor automático de PDFs. O agente recebe os Markdown instalados: **conceitos são sintetizados em regras de decisão, checklists, cautelas por engine e critérios de validação**, carregados sob demanda. Os PDFs enviados localmente não são distribuídos neste repositório.

| Fonte fornecida | Conceitos incorporados | Manuais relacionados |
| --- | --- | --- |
| Martin Kleppmann — *Designing Data-Intensive Applications* | Confiabilidade, percentis e carga, evolução de schema, replicação, lag, consistência e particionamento | [`arquitetura/08`](references/arquitetura/08-arquitetura-internals-distribuidos.md), [`operacoes/07`](references/operacoes/07-zero-downtime-seguranca-runbooks.md), [`operacoes/11`](references/operacoes/11-dbre-confiabilidade-capacidade.md) |
| Alex Petrov — *Database Internals* | Páginas, buffer/cache, B-Tree e LSM, WAL, recuperação e controle de concorrência | [`arquitetura/08`](references/arquitetura/08-arquitetura-internals-distribuidos.md), [`sql/09`](references/sql/09-sql-performance-indexacao.md) |
| Silberschatz, Korth e Sudarshan — *Database System Concepts*, 6ª edição | Modelo relacional, álgebra/SQL, otimização, transações, serializabilidade e recuperação | [`modelagem/01`](references/modelagem/01-relacionamentos-e-modelagem.md), [`sql/02`](references/sql/02-tsql-fundamentos-itzik.md), [`sql/09`](references/sql/09-sql-performance-indexacao.md) |
| Celso Barbieri — *BI — Business Intelligence: Modelagem & Tecnologia* (Axcel Books do Brasil, 2001; trecho fornecido) | Cadeia de decisão, fontes operacionais, ODS, ETL, DW/Data Mart, OLAP e qualidade/adoção | [`bi/04`](references/bi/04-bi-e-data-warehousing.md) |

<details>
<summary>Bibliografia complementar usada como apoio</summary>

- Itzik Ben-Gan — *T-SQL Fundamentals*
- Markus Winand — *SQL Performance Explained*; **Use The Index, Luke!**
- Bill Karwin — *SQL Antipatterns*
- Scott W. Ambler e Pramod J. Sadalage — *Refactoring Databases: Evolutionary Database Design*
- Henrietta Dombrovskaya, Boris Novikov e Anna Bailliekova — *PostgreSQL Query Optimization*
- Silvia Botros e Jeremy Tinley — *High Performance MySQL*
- Benjamin Nevarez — *High Performance SQL Server*
- Ralph Kimball e Margy Ross — *The Data Warehouse Toolkit*
- Marco Russo e Alberto Ferrari — *The Definitive Guide to DAX*; *Tabular Modeling in Microsoft SQL Server Analysis Services*
- Laine Campbell e Charity Majors — *Database Reliability Engineering*
- Craig S. Mullins — *Database Administration: The Complete Guide to DBA Practices and Procedures*

</details>

Para comandos, limites e garantias, a documentação oficial da versão implantada prevalece sobre livros e artigos.

A bibliografia, documentação oficial e materiais de estudo estão detalhados em [`references/fontes/12-bibliografia-e-fontes.md`](references/fontes/12-bibliografia-e-fontes.md).

## 🛡️ Contrato operacional

Ao revisar SQL, schema ou uma mudança de produção, o agente deve:

1. Identificar engine, versão, edição, topologia e objetivo da mudança.
2. Declarar evidências observadas e separar inferências de hipóteses.
3. Classificar comandos como `READ-ONLY`, `MUTATING` ou `DESTRUCTIVE`.
4. Descrever locks, custo, segurança, replicação e compatibilidade relevantes.
5. Definir critérios de validação, interrupção e recuperação.

**Princípios:** menor privilégio; constraints no banco para invariantes; índice avaliado junto do workload; mudanças retrocompatíveis quando possível; backup considerado recuperável só depois de restore testado.

## 🔒 Segurança e limitações

- Trate SQL produzido pelo agente como proposta a revisar — especialmente DDL, DML, hints e manutenção.
- Não execute operações mutáveis ou destrutivas em produção sem autorização explícita, alvo inequívoco e plano de recuperação.
- Não coloque credenciais, PII, dumps ou dados reais em prompts, logs, issues ou commits.
- Valide recomendações em documentação oficial e em ambiente representativo; sintaxe e garantias dependem da engine e da versão.
- O repositório contém material de referência, não um produto de monitoramento ou um conjunto de testes automatizados contra bancos reais.

Leia [`SECURITY.md`](SECURITY.md) para reportar vulnerabilidades e [`CONTRIBUTING.md`](CONTRIBUTING.md) para propor melhorias.

## 🤝 Desenvolvimento e contribuição

Issues e pull requests são bem-vindos. Para recomendações de SQL, inclua versão da engine, premissas, risco operacional e como validar. Não adicione PDFs de livros ou trechos extensos protegidos por direitos autorais.

Antes de abrir um PR:

```bash
git diff --check
```

Use [Conventional Commits](https://www.conventionalcommits.org/) e consulte o [guia de contribuição](CONTRIBUTING.md).

## 🚀 Release e licença

- **Release atual:** [v2.2.0](https://github.com/gdspeixoto/gil-dba-skill/releases/tag/v2.2.0)
- **Licença:** [Apache License 2.0](LICENSE)
