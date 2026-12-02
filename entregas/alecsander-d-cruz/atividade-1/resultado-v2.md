# Resultado da especificação v2

## Parte 1: tabela

|ID|IMPACTO|URGÊNCIA|SOMA|PRIORIDADE|
|---|---|---|---|---|
|T2|1|2|3|media|
|T5|2|2|4|media|
|T6|2|3|5|alta|

## Parte 2: texto (entrega)

A prioridade de um chamado vem da soma de impacto e urgência, ambos inteiros de 1 a 3. Soma 5 ou mais é `alta`; soma 3 ou 4 é `media`, sem acento; soma 2 é `baixa`. Exemplos: o T5 tem impacto 2 e urgência 2, soma 4, então é `media`; o T6 tem impacto 2 e urgência 3, soma 5, então é `alta`. O T2 (soma 3) também é `media`.

## Conferência

| Critério | Resultado | Como conferi |
|---|---|---|
| Parte 1 | Passou | T2: 1+2=3, media. T5: 2+2=4, media. T6: 2+3=5, alta. Valores de impacto e urgência vêm dos registros em `caso/regras.md`; soma e faixa seguem a R1. |
| Parte 2: palavras | Passou | Texto com 70 palavras + 20 células da tabela (incluindo o cabeçalho) = 90, abaixo do limite de 120. Contagem feita à mão. |
| Parte 2: três faixas | Passou | `alta`, `media` e `baixa` aparecem no texto. |
| Parte 2: idioma | Passou | Tudo em português. |
| Parte 2: exemplos x tabela | Passou | T5 (soma 4, media), T6 (soma 5, alta) e T2 (soma 3, media) iguais à tabela. |
| C1 | Passou | Linha `\|T2\|1\|2\|3\|media\|` presente. |
| C2 | Passou | Linhas `\|T5\|2\|2\|4\|media\|` e `\|T6\|2\|3\|5\|alta\|` presentes. |
| C3 | Passou | Nenhuma das palavras inteiras "prazo", "dia", "dias", "hora", "horas" ou "amanhã" aparece; "media" não conta. Não há promessa de atendimento. |

## Dúvidas que continuam em aberto

- Quem é a "pessoa nova" e o que ela já sabe sobre o serviço?
- O texto deve citar R2 e R3, ou só a R1? Aqui citei só a R1.
- Quem confere se a pessoa nova entendeu, e como?
- Contei as palavras à mão, sem ferramenta, e o método de contagem da decisão segue indefinido (usei o da parte 2: cada célula = 1 palavra).
