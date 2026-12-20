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
8. **Arquitetura & Internals** (*Designing Data-Intensive Applications*, *Database Internals* e fundamentos de sistemas distribuídos)
9. **Performance SQL Multiengine** (índices, planos, seletividade, estatísticas, SARGability e tuning guiado por evidência)
10. **Code Review & Antipatterns** (semântica SQL, concorrência, idempotência, segurança e revisão de schema)
11. **Database Reliability Engineering** (SLI/SLO, observabilidade, capacidade, pooling, HA/DR e runbooks)
12. **Fontes e Aprendizado Contínuo** (bibliografia, documentação oficial e cursos)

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
    ├── 07-zero-downtime-seguranca-runbooks.md   # Zero-Downtime, LGPD/Segurança, DR e Triagem de Incidentes
    ├── 08-arquitetura-internals-distribuidos.md # Armazenamento, transações, replicação e sistemas distribuídos
    ├── 09-sql-performance-indexacao.md          # Planos, índices, estatísticas e protocolo de tuning
    ├── 10-sql-antipatterns-e-code-review.md     # Semântica, antipatterns e checklist de revisão
    ├── 11-dbre-confiabilidade-capacidade.md     # SLO, observabilidade, capacidade, HA/DR e automação
    └── 12-bibliografia-e-fontes.md              # Livros, documentação oficial e trilha de aprendizado
```

### Princípios de operação

- **Evidência antes de prescrição:** plano real, métricas, waits/locks e estatísticas sustentam diagnóstico; sem eles, declare hipótese e teste.
- **Índice junto da query:** avalie leitura, escrita, armazenamento, manutenção e distribuição do workload.
- **Dados sobrevivem ao código:** preserve integridade e compatibilidade enquanto versões antigas e novas coexistem.
- **DBRE com guardrails:** habilite mudanças seguras por automação, visibilidade, limites e rollback — não por veto sem análise.
- **Recuperação comprovada:** backup só é considerado recuperável após restore isolado, validado e cronometrado.

As ideias atribuídas a autores são sintetizadas em palavras próprias. A documentação oficial da versão da engine tem prioridade para sintaxe, limites e garantias.

---

## Como Instalar

### No OpenBot
1. Clone este repositório (ou baixe a pasta completa `gil-dba-skill/`).
2. Copie a pasta para o diretório local de skills do seu agente **Gil** (`gil-dba`) no OpenBot (mantendo `SKILL.md` na raiz da pasta e `references/` no mesmo nível).
3. No prompt do agente Gil, referencie a skill `gil-dba-skill`.

### Em outras ferramentas compatíveis (`agentskills.io`)
```bash
git clone https://github.com/gdspeixoto/gil-dba-skill.git ~/.agents/skills/gil-dba-skill
```
*(Ou copie a pasta para `.claude/skills/gil-dba-skill`, `.cursor/skills/gil-dba-skill`, etc.)*

---

## Licença

MIT — uso livre para adaptação ao padrão interno do seu time de engenharia e dados.
