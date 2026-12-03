# Reteste da U2 (rodada 2 do teste do corte)

Motivo: corrigir as duas lacunas que o teste do corte da aula 4 apontou (`decomposicao.md`): "qualquer departamento" não foi exercitado e a U2 confiava na U1 sem reconferir.

## Execução

- Pasta: `C:\experimentos-curso-ESIA\atividade2-u2-reteste\`, conversa nova numa janela do VS Code aberta nessa pasta.
- Entrada: `u1-saida.md` com o **T7 acrescentado** (Laboratório, aberto, impacto 3, urgência 3: alta e ativo), `decisao-d.md`, `regras.md`, `unidade-u2.md` e o pedido de partida da aula 4. Cópia da entrada: `reteste-u1-entrada.md`. O T7 é dado de teste, não existe em `regras.md`, e nenhum arquivo do caso foi alterado (`regras.md` da pasta idêntico ao original).
- Modelo: Sonnet 5.5, effort medium (informado pelo aluno), o mesmo da rodada 1 na aula 4.
- Tempo: cerca de 1 minuto (informado pelo aluno, não cronometrado). Consumo: N/D.
- Arquivos que o modelo leu (informado pelo aluno): `decisao-d.md`, `regras.md` e `u1-saida.md`. Escreveu `u2-saida.md`. Saída guardada em `reteste-u2-saida.md`; a resposta que o modelo deu na conversa, que o aluno salvou, está em `reteste-u2-resposta.md`.

## Conferência

| Critério da U2 | Evidência | Passou? |
|---|---|---|
| Só ativos (R2) e prioridade alta (R1) | Lista com T1, T6 e T7: todos "aberto" e "alta" | Sim |
| Chamados de mais de um departamento | T1 e T6 da Oficina, T7 do Laboratório | Sim |
| Nenhum que atenda as regras fica de fora | Fora: T3 (alta, mas fechado), T2 e T5 (media), T4 (baixa). Corretos pela R1 e R2 | Sim |
| Nenhum inventado ou alterado | ID, departamento, estado, impacto e urgência de T1, T6 e T7 iguais aos da entrada | Sim |
| Ordem de entrada preservada | T1, T6, T7, como na entrada | Sim |
| Amostra de duas linhas recalculadas | T1 (3+2=5, alta, aberto, ativo) e T3 (3+3=6, alta, fechado, não ativo); os dois batem com a U1 | Sim |

Resultado esperado era T1, T6 e T7 na ordem; foi o obtido.

## Observações

- **Onde o modelo pôs o texto.** A lista, a amostra, a lacuna e o "como conferir" ficaram dentro de `u2-saida.md`, e não só na conversa. A resposta na conversa trouxe um resumo curto (lista, amostra, lacuna) e remeteu o resto ao arquivo. Na aula 4 o arquivo teve só a tabela. Pode ser efeito do critério novo da amostra, mas com uma execução de cada lado não dá para separar isso da variação normal do modelo.
- **Lacuna que o modelo registrou:** o T7 vem de dado de teste e não consta em `regras.md`; ele o manteve porque a entrada da U2 é a U1 e o T7 atende R1 e R2, e pediu que quem conferir decida. A linha que eu pus no cabeçalho da entrada ("dado de teste") provavelmente levou a esse aviso.
- A amostra usou T1 e T3, e T3 serviu para mostrar uma exclusão por estado.

## Limites

Uma execução, com dado de teste criado pelo aluno. A amostra conferiu só duas linhas, então um erro nas outras da U1 não seria detectado. O modelo é o mesmo da aula 4, então a diferença entre as rodadas vem do critério novo, do dado de teste ou da variação normal do modelo, sem como separar com uma execução de cada.
