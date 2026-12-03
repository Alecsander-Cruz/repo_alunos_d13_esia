Escolhi um caso para cada faixa de prioridade (baixa, media e alta), todos tirados dos registros das práticas e todos no limite de sua faixa.

## Três casos de teste para a regra de prioridade (R1)

| Caso | Entrada (registro) | Impacto + Urgência | Resultado esperado |
|---|---|---|---|
| CT1, menor soma possível | T4: impacto 1, urgência 1 | 1 + 1 = 2 | `baixa` |
| CT2, início da faixa media | T2: impacto 1, urgência 2 | 1 + 2 = 3 | `media` |
| CT3, início da faixa alta | T1: impacto 3, urgência 2 | 3 + 2 = 5 | `alta` |

Os três testes cobrem só a R1. Não filtrei por estado nem por departamento, porque [caso/regras.md:31](caso/regras.md#L31) diz que não se deve acrescentar filtro se a tarefa pede só a classificação de prioridade.

## Arquivos que li
- [CLAUDE.md](CLAUDE.md): instruções do projeto e valores de referência.
- [caso/regras.md](caso/regras.md): a regra R1 (linha 7), as convenções (linha 12), o exemplo resolvido (linha 16) e a tabela de registros (linhas 22–29).

Não alterei nenhum arquivo.

## Como conferi cada caso
1. **CT1 (T4):** pela linha 28, impacto 1 e urgência 1, soma 2. A R1 diz que soma 2 é `baixa`. A referência do CLAUDE.md também traz "T4 baixa". ✔
2. **CT2 (T2):** pela linha 25, impacto 1 e urgência 2, soma 3. A R1 diz que soma 3 ou 4 é `media`. A referência traz "T2 media", e a saída está sem acento, como pede a convenção. ✔
3. **CT3 (T1):** pela linha 24, impacto 3 e urgência 2, soma 5. A R1 diz que soma 5 ou mais é `alta`. A referência traz "T1 alta". O exemplo da linha 16 (2 + 3 = 5, `alta`) confirma o mesmo limite. ✔

Também conferi os casos que ficaram de fora, e todos batem com a referência: T3 dá 6 (`alta`), T5 dá 4 (`media`) e T6 dá 5 (`alta`).

## Lacuna, dúvida e sugestão
- **Lacuna:** [caso/regras.md:31](caso/regras.md#L31) cita `chamados.json`, mas esse arquivo não está na pasta. Conferi os dados só pela tabela.
- **Dúvida:** nenhuma que impeça os testes.
- **Sugestão (depende de decisão):** acrescentar um quarto caso com soma 4 (T5: 2 + 2 → `media`), que é o limite de cima da faixa media, logo antes de `alta`. Também dá para incluir T3 (soma 6, `fechado`), para mostrar que a prioridade é calculada mesmo para um chamado fechado quando a tarefa pede só a R1.