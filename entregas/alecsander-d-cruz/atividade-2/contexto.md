# Decisão de contexto

Tarefa: para uma pessoa da Oficina, listar os chamados ativos que ela pode visualizar, com ID e prioridade, na ordem de entrada (pergunta fixa da aula 5; resposta esperada: T1 alta, T4 baixa, T6 alta) · Modelo/configuração: Sonnet 5.5 e Opus 5.5, effort medium, extensão do Claude Code no VS Code; cada condição numa conversa nova, em pasta com só `entrada.md`.

| Item | Incluí ou retirei? | Posição | Motivo |
|---|---|---|---|
| R1, prioridade | incluí | 1º | Dá a prioridade de cada chamado (Q3) |
| R2, estados | incluí | 2º | Define os ativos e a ordem (Q2) |
| R3, visibilidade | incluí | 3º | Sem ela os dois modelos apontaram a lacuna e a lista final não saiu (Q4 = 0) |
| Dados T1 a T6 | incluí | último | É a entrada da tarefa |
| 24 notas sem relação com os chamados | retirei | n/a | Não melhoraram a qualidade; deixam o arquivo 7,4 vezes maior |

## Evidência
Mesma pergunta e mesmos critérios Q1 a Q4 (qualidade de 0 a 4) nas quatro condições. Uma execução por condição e por modelo.

| Condição | Caracteres | Qualidade Sonnet | Qualidade Opus | Tarefa concluída | Tempo | Consumo |
|---|---|---|---|---|---|---|
| mínima (sem R3) | 588 | 3 | 3 | não | < 1 min | N/D |
| completa | 725 | 4 | 4 | sim | < 1 min | N/D |
| invertida (ordem dos blocos trocada) | 725 | 4 | 4 | sim | < 1 min | N/D |
| ruído (completa mais 24 notas) | 5348 | 4 | 4 | sim | < 1 min | N/D |

Tempo: "menos de 1 minuto", informado pelo aluno e não cronometrado. Consumo: N/D, porque a conta não mostrou. Caracteres medem o arquivo, não tokens. Notas Q1 a Q4 dadas pelo Claude Code; o aluno conferiu as da mínima. Registro completo em `evidencias/aula-5/registro.md`.

## Escolha e limite
Para esta tarefa fico com a condição **completa**: é o menor contexto que conclui a tarefa. A R3 fica, porque é a única informação que muda o resultado. As 24 notas saem. A ordem dos blocos não fez diferença aqui (invertida empatou com a completa).

Limite: uma execução por condição e modelo, tarefa simples e seis chamados. O ruído de cerca de 5 mil caracteres não atrapalhou, mas isso não mostra que o ruído seja inofensivo em contextos maiores. Tempo não distingue as condições e o consumo não foi medido.
