# Política de Segurança

## Reportar uma vulnerabilidade

Não publique credenciais, exploits funcionais ou detalhes de uma vulnerabilidade não corrigida em uma issue pública.

Use, de preferência, **Report a vulnerability** na aba **Security** deste repositório, se o GitHub disponibilizar o recurso. Se o recurso não estiver disponível, contate o mantenedor em [gdspeixoto.ssa@outlook.com](mailto:gdspeixoto.ssa@outlook.com) com o assunto `Security report — Gil DBA Skill`.

Inclua, quando possível:

- arquivo, trecho e versão/tag afetados;
- cenário e impacto potencial;
- passos mínimos para reproduzir, com dados e segredos removidos;
- mitigação conhecida, se houver.

Não envie senhas, tokens, dados pessoais reais, backups ou dumps. Aguarde uma resposta antes de divulgar publicamente os detalhes. O mantenedor confirmará o recebimento e combinará os próximos passos; não há SLA de resposta garantido.

## Escopo

Esta política cobre o conteúdo versionado neste repositório: instruções da skill, documentação e exemplos. A skill não se conecta automaticamente a bancos e não substitui controles do ambiente do usuário.

## Uso seguro

- Revise comandos gerados antes de executar; exemplos podem precisar de adaptação à engine e à versão.
- Não execute alterações destrutivas em produção sem autorização, validação do alvo e plano de recuperação.
- Não inclua credenciais, PII ou dados de produção em prompts, issues, logs, commits ou ambientes de teste.
- Confirme em documentação oficial as garantias de locking, DDL online, backup e recuperação.
