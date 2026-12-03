# Aula 4 · Dividir a demanda D

Demanda D (`caso/demandas.md`): "A supervisão da manutenção quer acompanhar os chamados de prioridade alta de todos os departamentos".

Objetivo do conjunto: definir como a supervisão da manutenção, pelo papel supervisão, passa a ver a lista de chamados ativos de prioridade alta (R1 e R2) de todos os departamentos, sem alterar a R3 para os demais casos.

Versão anterior do objetivo, escrita antes de abrir a seção D: "definir como a supervisão da manutenção passa a ver a lista de chamados ativos de prioridade alta (R1 e R2) de todos os departamentos, sem alterar a R3 até que o responsável decida a exceção de visibilidade". Mudou depois da decisão D.

| Unidade | Entrada | Saída | Critério de aceite | Depende de | Quem confere |
|---|---|---|---|---|---|
| U1 · Classificar os chamados | `caso/regras.md` (R1, R2 e registros T1 a T6) | `u1-saida.md`: tabela Markdown com ID, departamento, estado, impacto, urgência, soma, prioridade e ativo (sim/não), na ordem recebida | Cada soma e cada prioridade seguem a R1; "ativo" segue a R2; seis linhas, na ordem T1 a T6; nenhum chamado inventado ou alterado | nenhuma | quem escreve os testes, comparando cada linha com R1 e R2 |
| U2 · Montar a lista do papel supervisão | `u1-saida.md` e a decisão D (`caso/decisoes-confirmadas.md`, seção D) | `u2-saida.md`: uma tabela Markdown com ID, departamento, estado, impacto, urgência e prioridade | A lista é a visão do papel supervisão: só chamados ativos (R2) e de prioridade alta (R1), de qualquer departamento; nenhum chamado que atenda as regras fica de fora; nenhum chamado inventado ou alterado; a ordem de entrada é preservada | U1; decisão D | alguém da supervisão ou colega de equipe que não seja quem executou a U2 |

Exemplo de ordem preservada: se a entrada for T1 (aberto), T3 (fechado), T4 (em_andamento) e T2 (em_andamento), a saída mantém T1, T4 e T2, nessa ordem. O exemplo mostra só a ordem; o filtro de prioridade alta também vale.

## Passagem entre unidades

U1 entrega `u1-saida.md`, uma tabela Markdown com as oito colunas acima. U2 recebe esse arquivo e o trecho da decisão D, e não lê `caso/regras.md` de novo. Assim, a prioridade e o estado ativo vêm conferidos da U1, e a regra de visibilidade vem da decisão.

## Decisão humana

Perguntas marcadas antes de abrir a seção D:

1. A supervisão da manutenção pode ver chamados de todos os departamentos (exceção à R3)? Quem autoriza?
2. "Acompanhar" é ver uma lista, ou inclui notificar ou exportar?
3. A lista inclui chamados fechados (exceção à R2)?

Quem decide, como marcado antes: responsável pelas regras do serviço (a confirmar).

Lacuna percebida ao montar a primeira versão da U2: a R3 vale por departamento, e a demanda não diz a qual departamento a supervisão pertence.

### Resposta do responsável (seção D de `caso/decisoes-confirmadas.md`)

"A demanda D conflita com R3 e só pode avançar com decisão de quem responde pelo acesso. Decisão registrada para o exercício da aula 4: criar o papel supervisão. Quem tem esse papel visualiza os chamados ativos de prioridade alta de qualquer departamento; os demais casos seguem R3. R1 e R2 não mudam. A decisão vale só para o pacote da aula 4; as aulas 5 e 6 continuam com R3 original."

| Pergunta | Resposta | Efeito na decomposição |
|---|---|---|
| 1 | Sim, pelo papel supervisão. Quem decide é quem responde pelo acesso. | U2 passa de duas versões para uma lista só, a do papel supervisão. |
| 2 | "Visualiza". Notificar e exportar não aparecem. | A saída continua sendo uma lista; nada de notificação ou exportação. |
| 3 | Não. R1 e R2 não mudam. | Só entram `aberto` e `em_andamento`. |
| Lacuna do departamento | O papel vê qualquer departamento. | A lacuna deixa de existir. |

Mudanças feitas depois da decisão: a U2 passou a receber o trecho da decisão D como entrada, o critério passou a citar o papel supervisão e a saída virou uma tabela só. A U1 não mudou.

## Teste do corte

U1 e U2 foram executadas em conversas novas (Sonnet 5.5, effort medium), com o pedido de partida da prática. As duas saídas atenderam aos critérios, e a passagem bastou: a U2 filtrou pelas colunas Prioridade e Ativo da U1 e não apontou lacuna.

O que o teste revelou para revisar: os dados T1 a T6 não têm chamado ativo de prioridade alta fora da Oficina, então "qualquer departamento" não foi exercitado; e a U2 confia na U1 sem conferir as regras. Detalhes em `registro.md`.
