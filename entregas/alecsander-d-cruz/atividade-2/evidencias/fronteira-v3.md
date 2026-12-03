Usei só a regra R1, porque a tarefa pede apenas a classificação de prioridade. Não apliquei filtro por estado nem por departamento.

| Chamado | Impacto | Urgência | Soma | Prioridade |
|---|---:|---:|---:|---|
| T5 | 2 | 2 | 4 | `media` |
| T6 | 2 | 3 | 5 | `alta` |

**Por que as prioridades são diferentes:** os dois chamados têm o mesmo impacto (2). O que muda é a urgência: 2 no T5 e 3 no T6. Pela R1, soma 3 ou 4 dá `media` e soma 5 ou mais dá `alta`. A soma do T5 é 4, então ele fica na faixa `media`. A urgência maior do T6 leva a soma a 5, exatamente o mínimo da faixa `alta`. Basta um ponto a mais em um dos fatores para o chamado mudar de faixa.

**Conferência:** os dois resultados batem com a referência do CLAUDE.md (T5 `media`, T6 `alta`).

**Lacuna:** o regras.md diz que os mesmos dados estão em `chamados.json`, mas esse arquivo não está na pasta. Conferi os valores pela tabela "Os registros das práticas" em [caso/regras.md](caso/regras.md#L28-L29).