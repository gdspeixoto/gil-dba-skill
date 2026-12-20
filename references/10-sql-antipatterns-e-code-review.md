# 10 — SQL Antipatterns, Semântica e Code Review

Use este checklist para revisar SQL, migrations, ORM-generated SQL e acesso a dados. O objetivo não é impor estilo; é achar riscos de correção, segurança, concorrência, desempenho e manutenção.

## 1. Antipatterns de modelagem e acesso

| Padrão de risco | Por que falha | Revisão/correção orientada por evidência |
| --- | --- | --- |
| **ID como substituto de integridade** | PK existe, mas duplicidade/órfãos e regras reais não têm `UNIQUE`, FK ou `CHECK`. | Identifique invariantes, valide dados existentes e introduza constraint em etapas. |
| **Polimorfismo sem FK verificável** | `entity_type + entity_id` pode apontar para tabela inexistente. | Considere supertipo, tabelas de associação, FKs reais ou validação transacional explícita com trade-off registrado. |
| **EAV para atributos conhecidos** | Tipos, constraints e consultas ficam difíceis de validar; joins e pivot explodem. | Use colunas tipadas para atributos estáveis; JSON apenas para extensão com schema/versionamento e consultas definidas. |
| **Lista delimitada em uma coluna** | Integridade, filtro e concorrência da lista ficam frágeis. | Normalize para tabela associativa; escolha JSON somente quando a semântica/documento justificar. |
| **Tabelas genéricas “para tudo”** | Constraints e ownership ficam ambíguos; cruzamento de domínio vira convenção. | Separe entidade/ownership ou documente contrato polimórfico com validação e índices apropriados. |
| **Soft delete sem política** | Unicidade, FKs, retenção, queries e privacidade divergem. | Defina semântica, índice filtrado/parcial compatível, propagação, restauração e retenção. |
| **Flag de status contraditória** | Múltiplas colunas codificam o mesmo estado e entram em conflito. | Use state machine/constraint e transições válidas; não deixe estado derivável duplicado sem estratégia. |
| **Indexar toda coluna ou duplicar índices** | Multiplica custo de escrita e manutenção, sem necessariamente ajudar o plano. | Liste queries, prefixos cobertos, constraints e métricas de uso numa janela representativa. |
| **N+1 via ORM** | Uma query por item aumenta round trips e latência. | Inspecione SQL real; compare join/projection, batch e eager loading evitando explosão cartesiana. |
| **Carga de entidade inteira** | Traz colunas/relacionamentos sem necessidade e acopla serialização ao schema. | Projete colunas necessárias e limites de paginação; cuide da consistência na projeção. |

Bill Karwin, *SQL Antipatterns*, é referência de padrões de risco; trate o livro como catálogo para investigar, não como veto automático a uma técnica sem contexto.

## 2. Semântica SQL que costuma causar bugs

- **NULL:** comparação com `NULL` resulta em UNKNOWN; use `IS NULL`, examine lógica de `NOT IN`, outer joins e constraints nullable.
- **Ordem lógica:** `WHERE`, agrupamento, `HAVING`, projeção e ordenação têm regras que afetam alias, agregações e filtros.
- **Determinismo:** ordenação sem chave única não garante ordem entre empates; `TOP`/`LIMIT` sem `ORDER BY` não define quais linhas.
- **Agregação:** diferencie count de linhas, count de valores não nulos e soma de conjunto vazio; confirme tratamento de NULL.
- **Arredondamento e tipos:** evite conversões implícitas, perda de precisão/escala, overflow e dependência de locale/timezone.
- **Fuso horário:** armazene instante e fuso/offset conforme requisito de negócio; período civil não é sempre duração fixa.
- **Collation:** caixa, acentos, ordenação e comparação podem mudar entre ambientes e índices.
- **Window functions:** declare `PARTITION BY`, `ORDER BY` e frame explicitamente quando o default puder surpreender; desempate precisa ser determinístico.
- **CTE/recursão:** valide ciclo, profundidade, cardinalidade e limite de recursão; CTE pode ser inlined ou materializada conforme engine/otimizador.
- **`MERGE`/upsert:** avalie bugs/concorrência e comportamento da versão específica; prefira padrão documentado e transacionalmente correto.

## 3. Segurança de queries

- Use parâmetros bindados para valores. Nunca concatene input do usuário em SQL, identificadores, cláusulas `ORDER BY` ou nome de tabela.
- Se identificador dinâmico for necessário, use allowlist e quoting específico da engine; parâmetros geralmente não substituem identificadores.
- Limite resultados e tempo; evite query arbitrária de usuários, funções privilegiadas e acesso cross-tenant.
- Proteja contra *tenant escape*: todo caminho de leitura/escrita deve incluir contexto de tenant e validar authorization na camada correta, com RLS quando apropriado.
- Evite conceder `EXECUTE`/DDL genérico ao usuário de aplicação; revise `SECURITY DEFINER`, ownership e search path nas funções.
- Redija logs: remova tokens, PII e parâmetros sensíveis; query text em catálogo/log também pode conter informação.

## 4. Transações e idempotência

1. Defina claramente o limite transacional e as invariantes a preservar.
2. Prefira atualização condicional atômica (`UPDATE ... WHERE version = ...`) ou constraint a padrão read-then-write vulnerável a corrida.
3. Se usar optimistic concurrency, verifique contagem de linhas/versão e devolva conflito; não transforme conflito em sucesso silencioso.
4. Para retries, identifique erro transitório, implemente limite + backoff/jitter e torne a operação idempotente.
5. Use chave de idempotência com escopo, retenção, unicidade e resultado armazenado para operações externas/repetíveis.
6. Em outbox, grave evento e alteração de estado na mesma transação local; publique com entrega pelo menos uma vez e consumidor idempotente.
7. Evite manter lock enquanto chama serviço externo; use workflow/saga quando não houver transação distribuída viável.

## 5. Checklist de PR de SQL/schema

### Correção e modelo

- [ ] PK/FK/UNIQUE/CHECK representam invariantes necessárias? Nullability e defaults são intencionais?
- [ ] Cascades e soft delete são seguros para volume e retenção?
- [ ] Tipos, precisão, collation, timezone e compatibilidade foram revisados?
- [ ] A query trata NULL, empates, conjunto vazio e concorrência conforme regra de negócio?

### Performance e escala

- [ ] SQL real, plano e volume representativo foram inspecionados?
- [ ] Índices atendem consultas observadas e não criam over-indexing?
- [ ] Paginação tem ordenação estável; batch tem checkpoint e limite?
- [ ] Há risco de scan, lock, spill, log/WAL, replica lag, N+1 ou fan-out?

### Segurança e deploy

- [ ] Inputs são parametrizados; privilégios seguem menor privilégio?
- [ ] PII/segredos não vazam em SQL, logs, fixtures, relatórios ou testes?
- [ ] App antiga e nova coexistem durante rolling deploy?
- [ ] Script tem timeout, observabilidade, critério de aborto, validação e rollback?
- [ ] Testes cobrem concorrência e falhas parciais, não somente happy path?

## 6. Formato de saída para uma revisão

Ordene achados por severidade (`CRÍTICO`, `ALTO`, `MÉDIO`, `BAIXO`), com:

```text
[SEVERIDADE] arquivo:linha — problema observável
Evidência: trecho/plano/constraint e condição de reprodução
Impacto: correção, segurança, disponibilidade ou custo
Correção: proposta concreta e versão/engine aplicáveis
Validação: teste positivo, concorrente e caso de borda
```

Não marque código como “aprovado” só porque compila. Se faltarem evidências, registre como ressalva ou pergunta bloqueante, sem inventar impacto.
