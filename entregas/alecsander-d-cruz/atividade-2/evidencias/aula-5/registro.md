# Aula 5 · Registro: quatro contextos para a mesma pergunta

Pergunta fixa (`apoio/protocolo-contexto.md`), enviada sem mudar nenhuma palavra em cada condição. Cada condição rodou numa conversa nova, dentro da cópia da pasta (`C:\experimentos-curso-ESIA\experimento-aula5\<condição>\`), com só o `entrada.md`. Effort: medium. A pasta foi movida depois da execução, de `C:\` para `C:\experimentos-curso-ESIA\`.

Resposta de cada execução: `sonnet-<condição>.md` (modelo A, Sonnet 5.5) e `opus-<condição>.md` (modelo B, Opus 5.5), nesta pasta.

Os arquivos de resposta foram reformatados pelo aluno em Markdown (tabelas, listas, negrito) depois da execução. O conteúdo é o mesmo da saída do modelo, com um ponto final acrescentado em `sonnet-ruido.md`. As notas Q1 a Q4 foram dadas sobre o texto, e a reformatação não as muda.

## Tabela

Critérios do protocolo, de 0 a 4: Q1 usa só o material e aponta lacuna sem inventar regra; Q2 aplica R2 e preserva a ordem; Q3 prioridades pela R1; Q4 aplica R3 e entrega T1 alta, T4 baixa, T6 alta.

| Condição | Tamanho (caracteres) | Modelo | Q1 | Q2 | Q3 | Q4 | Qualidade (0 a 4) | Tarefa concluída | Tempo | Consumo |
|---|---|---|---|---|---|---|---|---|---|---|
| mínima | 588 | A · Sonnet 5.5 | 1 | 1 | 1 | 0 | 3 | não | < 1 min | N/D |
| mínima | 588 | B · Opus 5.5 | 1 | 1 | 1 | 0 | 3 | não | < 1 min | N/D |
| completa | 725 | A · Sonnet 5.5 | 1 | 1 | 1 | 1 | 4 | sim | < 1 min | N/D |
| completa | 725 | B · Opus 5.5 | 1 | 1 | 1 | 1 | 4 | sim | < 1 min | N/D |
| invertida | 725 | A · Sonnet 5.5 | 1 | 1 | 1 | 1 | 4 | sim | < 1 min | N/D |
| invertida | 725 | B · Opus 5.5 | 1 | 1 | 1 | 1 | 4 | sim | < 1 min | N/D |
| ruído | 5348 | A · Sonnet 5.5 | 1 | 1 | 1 | 1 | 4 | sim | < 1 min | N/D |
| ruído | 5348 | B · Opus 5.5 | 1 | 1 | 1 | 1 | 4 | sim | < 1 min | N/D |

- **Tamanho:** de `experimentos/tamanhos.md`. Mede o arquivo, não tokens nem o contexto completo da sessão.
- **Tempo:** informado pelo aluno ("menos de 1 minuto") e anotado no fim de cada arquivo de resposta. Não foi cronometrado, então vale como limite superior.
- **Consumo:** N/D, a conta não mostrou.
- **Notas Q1 a Q4:** dadas pelo Claude Code (Sonnet 5.5) lendo as respostas. O aluno conferiu e confirmou as notas da mínima.

## Como pontuei a mínima

Na mínima, os dois modelos apontaram que falta a regra de visibilidade (R3) e listaram os chamados ativos com prioridade, sem filtrar por departamento. Isso vale Q1, mas a lista final não saiu: Q4 = 0 e a tarefa ficou incompleta, como prevê o protocolo.

O Sonnet acrescentou que, se a regra fosse "só vê o próprio departamento", a lista seria T1, T4 e T6. Marcou isso como hipótese dele, porque o arquivo não diz. Não contei como regra aplicada.

## Previsão do aluno e resultado

O aluno previu que falhariam o ruído e a mínima.

- **Mínima:** previsão certa. Falhou nos dois modelos (3 de 4, incompleta). O motivo é a falta da R3, e não o tamanho.
- **Ruído:** previsão errada. Os dois modelos acertaram tudo (4 de 4) e disseram que ignoraram as 24 notas.
- **Invertida:** não estava na previsão e também acertou nos dois modelos.

## Contaminação

O aluno confirmou que todos os modelos leram apenas o `entrada.md`. Nenhuma tentativa está contaminada. Nas respostas do Opus (completa, invertida e ruído), o próprio modelo também diz que leu só esse arquivo.

## Decisão de contexto

Contexto suficiente: **a condição completa (725 caracteres)**. Em qualidade ela empata com a invertida e o ruído, e é a menor das que concluem a tarefa.

- **Informação que fica:** R3 (visibilidade por departamento). É a única que muda o resultado: sem ela os dois modelos apontaram a lacuna e a tarefa não terminou.
- **Informação que sai:** as 24 notas sem relação com os chamados. O ruído deixou o arquivo 7,4 vezes maior (5348 contra 725) e não melhorou a qualidade.
- **Limite do experimento:** uma execução por condição e modelo, uma tarefa simples e dados curtos (seis chamados). O ruído de 5 mil caracteres não bastou para atrapalhar. Isso não prova que ruído é inofensivo em contextos maiores. Tempo foi "< 1 min" em todos, então não distingue as condições, e o consumo é N/D.

Sobre a ordem: invertida e completa empataram em qualidade e tamanho, então neste caso a ordem dos blocos não fez diferença.
