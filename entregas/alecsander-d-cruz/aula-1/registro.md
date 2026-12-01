# Registro da prática da aula 1

- Nome: Alecsander D. Cruz
- Dupla ou grupo: dupla simulada
- Modelo exibido no Claude Code: Sonnet 5.5 (medium)
- Origem dos resultados (execução, execução observada, inspeção manual ou simulação): execução, com dupla simulada: fiz o papel do colega em outra janela, passando só o texto do pedido

## 1. O que produzi e qual foi a minha parte

Escrevi `pedido-v1.md` e `pedido-v2.md` nos cinco campos do modelo, explicando a R2 do caso Fila Clara a partir do pedido de partida. Fiz o papel do colega: executei o v1 e o v2 em outra janela, só com o texto do pedido, e guardei as respostas em `resposta-v1.md` e `resposta-v2.md`.
O Claude Code desta janela me orientou nas etapas e apontou fraquezas nos campos; o texto dos pedidos e as decisões foram meus.

## 2. O que conferi

| Critério | Evidência: trecho, linha ou cálculo | Passou? |
|---|---|---|
| Resposta com até 80 palavras | Menos de 80 palavras; contagem manual aproximada: 58 (`resposta-v2.md`) | Sim |
| Os 2 estados ativos aparecem no exemplo | "um chamado aberto, um fechado e um em_andamento" na entrada; "só o aberto e depois o em_andamento" na saída | Sim |
| `fechado` foi excluído | "sem incluir o fechado" | Sim |
| Ordem de entrada preservada | "o aberto e depois o em_andamento", mesma ordem da lista de entrada | Sim |
| Sem texto de conferência extra (lacuna do v1) | A resposta só traz a explicação; não tem o parágrafo "Conferi com os seus critérios" que apareceu em `resposta-v1.md`. Verificado por leitura, não é item do campo "Como vou conferir" | Sim, nesta execução |

## 3. O que o colega encontrou e o que mudei

Não precisei supor nada para conferir a resposta do v1. A lacuna que apareceu foi que o pedido não limitava o conteúdo da resposta: a IA acrescentou, além da explicação, um parágrafo conferindo meus critérios, que ninguém pediu (`resposta-v1.md`).
No v2, acrescentei em "Limites": "Não acrescente texto de conferência, apenas a resposta do pedido". Na resposta do v2 (`resposta-v2.md`) esse parágrafo não apareceu, nesta execução.

## 4. Minha resposta

Não precisei perguntar nada, porque a resposta estava bastante clara. Ela foi sucinta, mas explicou a regra R2 por inteiro, incluindo um exemplo. O que faltava no pedido não era uma informação, e sim um limite: dizer que a resposta devia trazer só a explicação, sem texto de conferência.
