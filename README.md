# Gil DBA — Agent Skill de Maestria em Banco de Dados (Nível IV)

Skill open-source no padrão **[Agent Skills (`agentskills.io`)](https://agentskills.io)** projetada para transformar agentes de IA (OpenBot, Claude Code, Codex, Cursor, Antigravity e compatíveis) em um **DBA Especialista Nível IV (Principal Database Architect, Production DBA, BI & SSAS Tabular Modeler)**.

Projetada com **Progressive Disclosure** (carregamento sob demanda): o arquivo `SKILL.md` raiz permanece enxuto e roteia o agente apenas para os manuais profundos necessários em `references/`, economizando contexto sem perder profundidade técnica.

---

## Base de Conhecimento (Livros e Referências Consolidadas)

Esta skill sintetiza práticas reais de engenharia de produção e os pilares dos seguintes livros e domínios:

1. **Modelagem Relacional & Maestria em Relacionamentos** (OLTP, Integridade Referencial, Herança TPH/TPT/Exclusive Arcs, Hierarquias, Soft Delete, EF Core/ORM)
2. ***T-SQL Fundamentals* — Itzik Ben-Gan** (Ordem Lógica de Processamento, Lógica de 3 Valores, *Set-Based Thinking*, Window Functions, `APPLY`, CTEs, `MERGE`)
3. ***High Performance SQL Server* — Benjamin Nevarez** (Query Optimizer, Cardinalidade, Estatísticas/Histogramas, Plan Cache, Parameter Sniffing, Query Store, Memory Grants, TempDB, Paralelismo, Columnstore, Wait Stats)
4. **Business Intelligence & Data Warehousing (Kimball)** (Star Schema, Grão, Tipos de Fato, Dimensões Conformadas, SCD Tipos 0–6, Bridge Tables, ETL/ELT Idempotente)
5. ***Tabular Modeling in Microsoft SQL Server Analysis Services* — Marco Russo & Alberto Ferrari** (Motor VertiPaq, Compressão, Relacionamentos 1:*, *Expanded Tables*, DAX FE vs SE, Calculation Groups, Particionamento/Refresh, RLS/OLS)
6. **Internals Multi-SGBD** (PostgreSQL 13–18 e MariaDB 10.6–11.x / MySQL 8.x)
7. **SRE de Dados & Governança** (Zero-Downtime Migrations *Expand & Contract*, Matriz de Impacto 8D, LGPD/RBAC, Backup/DR e Triagem de Incidentes)

---

## Estrutura da Skill

```text
gil-dba-skill/
├── README.md
├── SKILL.md                                     # Entry point e tabela de roteamento (agentskills.io)
└── references/
    ├── 01-relacionamentos-e-modelagem.md        # Relacionamentos OLTP, integridade, herança, hierarquias e EF Core
    ├── 02-tsql-fundamentos-itzik.md             # Fundamentos de T-SQL (Itzik Ben-Gan)
    ├── 03-sql-server-high-performance.md        # High Performance SQL Server (Benjamin Nevarez) + DMVs
    ├── 04-bi-e-data-warehousing.md              # BI, Data Warehouse, Star Schema, SCD 0–6 e ETL/ELT
    ├── 05-tabular-ssas-vertipaq-dax.md          # Tabular Modeling (SSAS/Power BI), VertiPaq e DAX
    ├── 06-postgresql-e-mariadb-internals.md     # PostgreSQL e MariaDB/MySQL internals
    └── 07-zero-downtime-seguranca-runbooks.md   # Zero-Downtime, LGPD/Segurança, DR e Triagem de Incidentes
```

---

## Como Instalar

### No OpenBot
1. Clone este repositório (ou baixe a pasta completa `gil-dba-skill/`).
2. Copie a pasta para o diretório local de skills do seu agente **Gil** (`gil-dba`) no OpenBot (mantendo `SKILL.md` na raiz da pasta e `references/` no mesmo nível).
3. No prompt do agente Gil, referencie a skill `gil-dba-maestria`.

### Em outras ferramentas compatíveis (`agentskills.io`)
```bash
git clone https://github.com/<seu-usuario>/<seu-repo>.git ~/.agents/skills/gil-dba-maestria
```
*(Ou copie a pasta para `.claude/skills/gil-dba-maestria`, `.cursor/skills/gil-dba-maestria`, etc.)*

---

## Licença

MIT — uso livre para adaptação ao padrão interno do seu time de engenharia e dados.
