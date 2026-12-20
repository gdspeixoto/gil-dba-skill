# Contribuindo

Obrigado pelo interesse em melhorar a Gil DBA Skill. O objetivo é ampliar a precisão e a segurança operacional sem transformar recomendações dependentes de contexto em regras universais.

## Antes de contribuir

1. Abra uma issue para discutir mudanças grandes ou controversas.
2. Para SQL e comportamento de engine, indique produto, versão e documentação de suporte.
3. Não inclua PDFs de livros, capítulos digitalizados, credenciais, connection strings, dados pessoais ou dumps de produção. O repositório ignora arquivos `*.pdf`.
4. Resuma fontes com palavras próprias e cite a referência; não reproduza trechos extensos protegidos.

## Como preparar uma alteração

1. Faça fork e crie uma branch curta (`docs/...`, `fix/...` ou `feat/...`).
2. Mantenha o `SKILL.md` conciso e atualize a tabela de roteamento quando criar uma nova referência.
3. Escreva instruções específicas por engine/versão. Se uma recomendação depender de configuração, workload ou edição, declare a condição.
4. Para exemplos mutáveis, explique pré-requisitos, impacto, validação, limites e rollback. Prefira exemplos read-only quando possível.
5. Atualize README e referências cruzadas afetadas.
6. Abra um pull request com problema, solução, fontes e validação.

## Checklist de validação

- [ ] `name` no frontmatter corresponde ao slug da skill (`gil-dba-skill`).
- [ ] A descrição é curta e compatível com os agentes suportados.
- [ ] Todos os caminhos citados em `SKILL.md` e README existem.
- [ ] SQL foi revisado para a engine e versão mencionadas; não mistura sintaxe entre produtos.
- [ ] Risco, concorrência, segurança de dados e reversão estão descritos quando relevantes.
- [ ] Não foram adicionados segredos, PII, PDFs ou conteúdo extenso de terceiros.
- [ ] `git diff --check` não aponta whitespace inválido.

Esta distribuição não possui atualmente um pipeline de testes automatizados de SQL. Não declare que um script foi executado ou validado em uma engine se isso não ocorreu.

## Commits

Use [Conventional Commits](https://www.conventionalcommits.org/), por exemplo:

```text
feat(skill): add PostgreSQL query tuning guidance
fix(sqlserver): clarify lock escalation guidance
docs(readme): improve provider installation instructions
security(skill): remove unsafe production example
```

Contribuições aceitas são distribuídas sob os termos da licença do projeto, Apache-2.0, conforme a licença e os direitos aplicáveis.
