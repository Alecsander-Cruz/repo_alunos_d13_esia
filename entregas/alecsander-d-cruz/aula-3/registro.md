# Registro da prática da aula 3

- Nome: Alecsander D. Cruz
- Dupla ou grupo: dupla simulada
- Modelo exibido no Claude Code: Sonnet 5.5 (medium), em todas as execuções
- Origem dos resultados (execução, execução observada, inspeção manual ou simulação): execução, com dupla simulada: fiz o papel do colega em outra janela, passando o texto da especificação com a instrução de executar e marcar C1, C2 e C3

## 1. O que produzi e qual foi a minha parte

Escolhi a demanda B (explicar a prioridade, R1) e pedi à IA uma história e três critérios (`rodada-1-ia.md`). Só depois abri `caso/decisoes-confirmadas.md`, escrevi a `especificacao-v1.md` e fiz o papel do colega: executei a v1 em outra janela e guardei a resposta em `resposta-colega.md`.
O Claude Code desta janela orientou as etapas, gravou no arquivo o texto que eu ditei e apontou fraquezas. As decisões foram minhas, mas adotei dele o formato das linhas de critério (registros T2, T5 e T6 e a conta na conferência) e o exemplo de C3 sobre prazo.

## 2. O que conferi

| Critério | Evidência: trecho, linha ou cálculo | Passou? |
|---|---|---|
| C1 (normal) | O texto traz `\|T2\|1\|2\|3\|media\|`. Em `caso/regras.md`, T2 tem impacto 1 e urgência 2; 1 + 2 = 3, e pela R1 soma 3 é media | Sim |
| C2 (fronteira) | O texto traz `\|T5\|2\|2\|4\|media\|` e `\|T6\|2\|3\|5\|alta\|`. T5: 2 + 2 = 4, media; T6: 2 + 3 = 5, alta (R1) | Sim |
| C3 (exclusão) | Nenhuma das palavras "prazo", "dia", "dias", "hora" ou "amanhã" aparece com sentido de prazo. A única ocorrência de "dia" é dentro de "media" | Sim, só por interpretação do contexto (uma busca literal por "dia" acharia "media") |

### Acréscimos da IA na rodada 1 (`rodada-1-ia.md`)

- Pediu "ao menos um exemplo" resolvido, e a decisão do responsável pede dois: um de soma 4 e outro de soma 5.
- Propôs um critério que não está nas regras nem nas decisões: a pessoa nova acertar a prioridade de um registro que ainda não viu, por exemplo o T4 (soma 2, baixa). O T4 aparece nessa proposta como registro de teste, e a decisão não pede nenhum exemplo de soma 2.

Conferi `caso/regras.md` e não achei regra de negócio inventada (prazo, e-mail, administrador, banco de dados ou autenticação).

## 3. O que o colega encontrou e o que mudei

O colega marcou C1, C2 e C3 como "passou", e nada ficou sem conferência (`resposta-colega.md`). Não precisei supor nem achei confuso nenhum ponto; o único problema foi o idioma: a resposta veio misturando português (a explicação) e inglês (conferência e notas), porque a v1 não diz em que língua responder.
Também apareceu que a busca pela palavra "dia" no C3 acha "media", palavra obrigatória do texto; o colega só passou o critério por interpretar o contexto.
Reescrevi o C3 para aceitar só palavras inteiras (não vale "dia" dentro de "media"): "Procurar no texto as palavras inteiras 'prazo', 'dia', 'dias', 'hora', 'horas' e 'amanhã', sem contar parte de outra palavra (como 'dia' em 'media'), e interpretar o sentido de cada uma no contexto. Nenhuma pode aparecer com sentido de prazo de atendimento."

## 4. Minha resposta

Em relação ao C1 e C2, as duas pessoas devem ter a mesma decisão (cada uma tem uma linha exata e uma conta para comparação), mas levando a C3 em consideração, existe a possibilidade de que eles não tenham a mesma conclusão por se tratar de um critério mais subjetivo, onde se precisa interpretar o contexto no qual cada palavra está inserida. C3 foi alterado para que apenas palavras completas sejam válidas para análise.
