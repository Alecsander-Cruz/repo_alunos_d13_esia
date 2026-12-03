# Especificação curta

Responsável: Alecsander D. Cruz · Versão: v2 da Atividade 1, com a técnica escolhida · Data: v2 em 02/12/2026; técnica acrescentada em 03/12/2026 · Tarefa: explicação da demanda B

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
- Os dois exemplos usam registros que já existem em `caso/regras.md` (T1 a T6), sem inventar dados. A decisão não diz se os exemplos podem ser inventados.

**Pergunta em aberto:**
- Quem é a "pessoa nova" e o que ela já sabe sobre o serviço?
- A explicação deve mencionar R2 e R3, ou só a prioridade (R1)?
- Quem confere se a pessoa nova entendeu, e como?
- Como contar as 120 palavras quando o texto inclui a tabela de exemplos? A decisão não define o método; na parte 2, cada célula da tabela conta como 1 palavra.

## Saída esperada
Um texto de até 120 palavras, com as três faixas; um exemplo que a soma seja 4 e outro que seja 5; o formato dos exemplos deve ser `|ID|IMPACTO|URGÊNCIA|SOMA|PRIORIDADE|`. Toda a resposta deve estar em português, inclusive qualquer instrução ou conferência que a acompanhe.

## Critérios de aceite
| ID | Dada esta entrada | Deve acontecer | Como vou conferir |
|---|---|---|---|
| C1 | Caso normal: registro T2, impacto 1 e urgência 2 | O texto traz uma linha `\|T2\|1\|2\|3\|media\|` | 1 + 2 = 3. Pela R1, soma 3 ou 4 é media. Comparar com a linha do texto: soma 3 e media sem acento |
| C2 | Caso de fronteira: registro T5, impacto 2 e urgência 2; registro T6, impacto 2 e urgência 3 | O texto traz uma linha `\|T5\|2\|2\|4\|media\|` e uma linha `\|T6\|2\|3\|5\|alta\|` | T5: 2 + 2 = 4. Pela R1, soma 3 ou 4 é media. Comparar com a linha do texto: soma 4 e media sem acento. T6: 2 + 3 = 5. Pela R1, soma maior ou igual a 5 é alta. Comparar com a linha do texto: soma 5 e alta |
| C3 | Caso de exclusão: o texto completo da explicação | O texto não promete prazo de atendimento | Procurar no texto as palavras inteiras 'prazo', 'dia', 'dias', 'hora', 'horas' e 'amanhã', sem contar parte de outra palavra (como 'dia' em 'media'), e interpretar o sentido de cada uma no contexto. Não passa se alguma aparecer como promessa de tempo, por exemplo "em 2 dias", "em 3 horas", "prazo de ..." ou "para amanhã". Fonte: decisão da demanda B ("sem prometer prazo de atendimento") e `regras.md` (não há regra de prazo) |

## Partes do trabalho
| Parte | Entrada | Saída | Depende de | Critério próprio |
|---|---|---|---|---|
| 1 | A R1 e os registros de práticas do arquivo `caso/regras.md` | A tabela no formato `\|ID\|IMPACTO\|URGÊNCIA\|SOMA\|PRIORIDADE\|` com os 3 exemplos: T2 (representando o C1 de um caso normal); e os exemplos T5 e T6 (representando o C2 com dois casos de fronteira) | nada | Para cada linha, pegar impacto e urgência em "Os registros das práticas" (`caso/regras.md`), somar e comparar soma e prioridade com a R1. Reprova se alguma linha divergir, por exemplo soma 5 com `media`. |
| 2 | A tabela, as faixas de `caso/regras.md` e as decisões da demanda B de `caso/decisoes-confirmadas.md` | Um texto de até 120 palavras, contendo as 3 faixas de prioridade; os dois exemplos com uma soma 4 e outra 5 (vindos da tabela); idioma da resposta em português; exemplos no formato `\|ID\|IMPACTO\|URGÊNCIA\|SOMA\|PRIORIDADE\|`; a tabela com os 3 exemplos (o T2 é um exemplo extra) e o texto | parte 1 | Passa se: o texto e a tabela somam até 120 palavras (cada célula conta 1); aparecem `alta`, `media` e `baixa`; tudo está em português; os exemplos são iguais à tabela da parte 1. Reprova se: passar de 120 palavras, usar outro idioma, faltar uma faixa ou uma linha divergir da tabela. |

## Técnica escolhida
**Pedido com exemplos (técnica B).** Esta especificação já exige exemplos resolvidos (T2, T5 e T6), então a técnica combina com o resultado pedido.

**Resultado que motivou a escolha** (aula 2, classificar D1 a D8 pela R1; Sonnet 5.5 e Opus 5.5, effort medium, 2 tentativas por modelo; gabarito próprio, não oficial): o pedido direto (A) acertou de 5 a 8 prioridades de 8; os exemplos (B) acertaram 8 de 8 nas quatro tentativas; a revisão (C) acertou de 6 a 7 na versão final e usou 2 chamadas. Detalhes em `evidencias/aula-2/registro.md`. A evidência vem de outra tarefa (classificar), por analogia.

**Situação em que não ajuda:** quando o caso está fora do que os exemplos cobrem, já que um exemplo só mostra o que contém, e quando a regra muda, porque os exemplos passam a estar desatualizados e precisam ser conferidos de novo. Nesses casos, escrever a regra no pedido vale mais do que acrescentar exemplos.

**Limite:** quatro tentativas por técnica, num caso fácil. Tempo ficou abaixo de 1 minuto por chamada e o consumo é N/D.
