# Especificação curta

Responsável: Alecsander D. Cruz · Versão: v1 · Data: 01/12/2026

## Necessidade e objetivo
Uma nova pessoa precisa entender os critérios de avaliação para definir a prioridade dos casos de Fila Clara.

## Entradas e fonte da verdade
`caso/regras.md`, regra R1; `caso/demandas.md` (demanda B); `caso/decisoes-confirmadas.md` (decisão da demanda B).

## Limites e dúvidas
**Confirmado** (`caso/regras.md` e `caso/decisoes-confirmadas.md`):
- A explicação é um texto de até 120 palavras (decisão do responsável, demanda B).
- Ela traz as três faixas da R1: `alta`, `media` e `baixa`.
- Ela traz um exemplo de soma 4 e outro de soma 5 (decisão).
- Ela não promete prazo de atendimento (decisão; `regras.md` diz que não há regra de prazo).
- Impacto e urgência são inteiros de 1 a 3, e `media` é escrito sem acento (R1).
- A tarefa é só de prioridade: não se acrescenta filtro por departamento (`regras.md`).

**Hipótese** (ainda sem decisão do responsável):
- O texto é corrido. A decisão diz só "texto", sem dizer se é corrido ou em tópicos.

**Pergunta em aberto:**
- Quem é a "pessoa nova" e o que ela já sabe sobre o serviço?
- A explicação deve mencionar R2 e R3, ou só a prioridade (R1)?
- Quem confere se a pessoa nova entendeu, e como?
- Os dois exemplos devem sair dos registros T1 a T6 de `caso/regras.md` ou podem ser inventados?

## Saída esperada
Um texto de até 120 palavras, com as três faixas; um exemplo que a soma seja 4 e outro que seja 5; o formato dos exemplos deve ser `|ID|IMPACTO|URGÊNCIA|SOMA|PRIORIDADE|`

## Critérios de aceite
| ID | Dada esta entrada | Deve acontecer | Como vou conferir |
|---|---|---|---|
| C1 | Caso normal: registro T2, impacto 1 e urgência 2 | O texto traz uma linha `\|T2\|1\|2\|3\|media\|` | 1 + 2 = 3. Pela R1, soma 3 ou 4 é media. Comparar com a linha do texto: soma 3 e media sem acento |
| C2 | Caso de fronteira: registro T5, impacto 2 e urgência 2; registro T6, impacto 2 e urgência 3 | O texto traz uma linha `\|T5\|2\|2\|4\|media\|` e uma linha `\|T6\|2\|3\|5\|alta\|` | T5: 2 + 2 = 4. Pela R1, soma 3 ou 4 é media. Comparar com a linha do texto: soma 4 e media sem acento. T6: 2 + 3 = 5. Pela R1, soma maior ou igual a 5 é alta. Comparar com a linha do texto: soma 5 e alta |
| C3 | Caso de exclusão: o texto completo da explicação | O texto não promete prazo de atendimento | Procurar no texto as palavras "prazo", "dia", "dias", "hora" e "amanhã" e interpretar o sentido de cada uma no contexto. Nenhuma pode aparecer com sentido de prazo de atendimento. Fonte: decisão da demanda B ("sem prometer prazo de atendimento") e `regras.md` (não há regra de prazo) |

## Partes do trabalho
| Parte | Entrada | Saída | Depende de | Critério próprio |
|---|---|---|---|---|
| 1 | [entrada] | [saída] | [nada/parte] | [critério] |
| 2 | [entrada] | [saída] | [parte] | [critério] |
