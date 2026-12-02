# Evidências da atividade 1

- Nome: Alecsander D. Cruz
- Dupla ou grupo: dupla simulada
- Modelo exibido no Claude Code: Sonnet 5.5 (medium), o mesmo da aula 3
- Origem dos resultados (execução, execução observada, inspeção manual ou simulação): execução, com dupla simulada: executei a `especificacao-v2.md` em outra janela, com a instrução "execute está especificação a seguir:" e o texto completo da v2; a resposta está em `resultado-v2.md`. A conferência dos critérios foi minha, feita à mão

## 1. Devolutiva do colega sobre a v1

Devolutiva completa em `aula-3/resposta-colega.md`. O colega marcou C1, C2 e C3 como "passou". A v1 não apresentou nenhum problema de coerência em relação aos critérios. O único problema foi o idioma: a resposta veio misturada entre inglês e português. Também apareceu que a busca pela palavra "dia" no C3 acha "media", palavra obrigatória do texto; o colega só passou o C3 por interpretar o contexto.

## 2. Conferência dos critérios da v2

| Critério | Evidência: trecho, linha ou cálculo | Passou? |
|---|---|---|
| C1 | O texto traz `\|T2\|1\|2\|3\|media\|`. Em `caso/regras.md`, T2 tem impacto 1 e urgência 2; 1 + 2 = 3, e pela R1 soma 3 é media (sem acento) | Sim |
| C2 | O texto traz `\|T5\|2\|2\|4\|media\|` e `\|T6\|2\|3\|5\|alta\|`. T5: 2 + 2 = 4, media; T6: 2 + 3 = 5, alta (R1) | Sim |
| C3 | Nenhuma das palavras inteiras 'prazo', 'dia', 'dias', 'hora', 'horas' ou 'amanhã' aparece no texto; o 'dia' dentro de 'media' não conta. Não há promessa de prazo | Sim |
| Parte 1 | Valores de impacto e urgência de T2, T5 e T6 vêm dos registros em `caso/regras.md`; soma e prioridade seguem a R1 (3 media, 4 media, 5 alta). Nenhuma soma 5 com media | Sim |
| Parte 2: palavras | 70 palavras no texto + 20 células da tabela (4 linhas × 5, com o cabeçalho) = 90, abaixo de 120 (cada célula conta 1 palavra) | Sim |
| Parte 2: três faixas | `alta`, `media` e `baixa` aparecem no texto | Sim |
| Parte 2: idioma | Toda a resposta veio em português, inclusive a conferência | Sim |
| Parte 2: exemplos x tabela | T5 (soma 4, media), T6 (soma 5, alta) e T2 (soma 3, media) iguais à tabela da parte 1 | Sim |

Conferi cada critério à mão, contra `caso/regras.md` e contra os critérios da v2. A IA da outra janela também marcou todos como "passou" por conta própria, sem eu ter pedido; a conferência acima é a minha.
