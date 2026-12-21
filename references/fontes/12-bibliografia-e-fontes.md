# 12 — Bibliografia e Fontes Primárias

Use esta lista para aprofundar ou validar recomendação. Livros ensinam conceitos e padrões; a documentação oficial da versão implantada determina sintaxe, limites e garantias atuais. Não cite uma fonte como prova sem consultar a seção relevante.

## 1. Livros por domínio

### Arquitetura, internals e fundamentos

- Martin Kleppmann, *Designing Data-Intensive Applications* — sistemas distribuídos, replicação, particionamento, transações e consistência.
- Alex Petrov, *Database Internals* — estruturas de armazenamento, índices, log, recuperação e sistemas distribuídos.
- Abraham Silberschatz, Henry F. Korth e S. Sudarshan, *Database System Concepts* — modelo relacional, SQL, transações, concorrência e recuperação.

### SQL, desempenho e modelagem

- Markus Winand, *SQL Performance Explained* e **Use The Index, Luke!** — índices, acesso e desempenho de consultas.
- Bill Karwin, *SQL Antipatterns* — riscos recorrentes de modelagem e acesso; use como checklist contextual, não como proibição mecânica.
- Itzik Ben-Gan, *T-SQL Fundamentals* — semântica e recursos de T-SQL.
- Scott W. Ambler e Pramod J. Sadalage, *Refactoring Databases: Evolutionary Database Design* — evolução de schema e compatibilidade.
- Henrietta Dombrovskaya, Boris Novikov e Anna Bailliekova, *PostgreSQL Query Optimization* — otimização no PostgreSQL.
- Silvia Botros e Jeremy Tinley, *High Performance MySQL* — desempenho e operação de MySQL; confira edição/versão frente à plataforma atual.
- Benjamin Nevarez, *High Performance SQL Server* — otimização e comportamento do SQL Server.

### Business Intelligence

- Celso Barbieri, *BI — Business Intelligence: Modelagem & Tecnologia* (Axcel Books do Brasil, 2001) — conceitos de BI, componentes de uma solução, integração/ETL, ODS, DW/Data Mart e suporte à decisão. O material fornecido para esta skill é um trecho curto, não uma cópia integral do livro.

### Operações, confiabilidade e BI

- Laine Campbell e Charity Majors, *Database Reliability Engineering* — confiabilidade, observabilidade, capacidade e operação.
- Craig S. Mullins, *Database Administration: The Complete Guide to DBA Practices and Procedures* — governança e práticas operacionais.
- Ralph Kimball e Margy Ross, *The Data Warehouse Toolkit* — modelagem dimensional e DW.
- Marco Russo e Alberto Ferrari, *The Definitive Guide to DAX* / *Tabular Modeling in Microsoft SQL Server Analysis Services* — modelo Tabular e DAX; consulte a edição adequada ao produto.

## 2. Documentação oficial — prioridade para detalhes de versão

Para cada resposta, prefira manual da versão implantada e links para a seção específica:

- PostgreSQL: `postgresql.org/docs/` — SQL, EXPLAIN, índices, MVCC, vacuum, WAL e replicação.
- Microsoft SQL Server: `learn.microsoft.com/sql/` — T-SQL, Query Store, índices, locking, Always On e backup/restore.
- MySQL: `dev.mysql.com/doc/` — InnoDB, optimizer, índices, replication e online DDL.
- MariaDB: `mariadb.com/kb/en/` — engine, optimizer, replication, DDL e backup.
- Microsoft Analysis Services/Power BI: `learn.microsoft.com/analysis-services/` e `learn.microsoft.com/power-bi/`.
- EF Core: `learn.microsoft.com/ef/core/` — migrations, concorrência, query translation e providers.

Verifique release notes, compatibilidade de edição, provider/driver e managed-service limitations. Recursos com o mesmo nome podem ter disponibilidade ou semântica diferente.

## 3. Aprendizado contínuo

- **CMU Database Group:** cursos Intro to Database Systems (15-445/645) e Advanced Database Systems (15-721), materiais e gravações disponíveis conforme oferta.
- **Modern SQL:** recursos de SQL moderno em `modern-sql.com`, validando suporte da engine/versão.
- **Percona Database Performance Blog:** análises sobre MySQL, PostgreSQL e operação de dados.
- **pganalyze, Cybertec e Depesz:** artigos/postmortems técnicos de PostgreSQL; confira versão e contexto.
- **Brent Ozar:** SQL Server, planos e diagnósticos; diferencie demonstração/heurística de documentação da plataforma.
- **Postgres.fm:** conversas e experiências da comunidade PostgreSQL; trate opinião como contexto, não garantia.

## 4. Hierarquia e validação de fontes

Ao resolver conflito, siga esta ordem:

1. Reprodução segura na versão/edição alvo e documentação oficial correspondente.
2. Código-fonte, release notes e issue oficial quando documentação não esclarecer.
3. Teste controlado representativo, com plano e medição reproduzível.
4. Livro técnico e material de curso, considerando a edição/versão.
5. Blog, vídeo, fórum e experiência comunitária como hipótese/apoio.

Registre título/URL, versão/data de consulta e qual afirmação a fonte suporta. Não copie longos trechos protegidos: sumarize com suas palavras e cite a origem. Não apresente uma citação como literal sem confirmar texto e atribuição.
