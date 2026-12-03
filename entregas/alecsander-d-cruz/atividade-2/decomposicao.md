# Decomposição

Tarefa: demanda D, "A supervisão da manutenção quer acompanhar os chamados de prioridade alta de todos os departamentos" (`caso/demandas.md`). Origem: prática da aula 4, revisada na Atividade 2.

Objetivo do conjunto: definir como a supervisão da manutenção, pelo papel supervisão, passa a ver a lista de chamados ativos de prioridade alta (R1 e R2) de todos os departamentos, sem alterar a R3 para os demais casos.

| Unidade | Entrada | Saída | Critério de aceite | Depende de | Quem confere |
|---|---|---|---|---|---|
| U1 · Classificar os chamados | `caso/regras.md` (R1, R2 e registros T1 a T6) | `u1-saida.md`: tabela com ID, departamento, estado, impacto, urgência, soma, prioridade e ativo (sim/não), na ordem recebida | Soma e prioridade seguem a R1; "ativo" segue a R2; seis linhas, T1 a T6; nenhum chamado inventado ou alterado | nenhuma | quem escreve os testes, comparando cada linha com R1 e R2 |
| U2 · Montar a lista do papel supervisão | `u1-saida.md`, a decisão D (`caso/decisoes-confirmadas.md`, seção D) e `caso/regras.md` (R1 e R2, só para a amostra) | `u2-saida.md`: uma tabela com ID, departamento, estado, impacto, urgência e prioridade | Só chamados ativos (R2) e de prioridade alta (R1), de qualquer departamento: entram chamados de mais de um departamento quando a entrada os tem; nenhum que atenda as regras fica de fora; nenhum inventado ou alterado; ordem de entrada preservada; **amostra:** duas linhas da U1 são recalculadas (soma, prioridade e ativo) a partir de impacto, urgência e estado, com R1 e R2 | U1; decisão D | alguém da supervisão ou colega que não tenha executado a U2 |

## Passagem entre unidades
A U1 entrega `u1-saida.md`, em tabela Markdown com as oito colunas. A saída da U1 é a entrada da U2. Depois da revisão, a U2 também recebe R1 e R2 de `regras.md`, mas só para recalcular a amostra; a classificação continua vindo da U1.

## Decisão humana
Perguntas marcadas antes de abrir a decisão: (1) a supervisão pode ver chamados de todos os departamentos, exceção à R3, e quem autoriza? (2) "acompanhar" é ver uma lista, notificar ou exportar? (3) entram chamados fechados, exceção à R2?

Resposta do responsável (seção D de `caso/decisoes-confirmadas.md`): criar o papel supervisão, que vê os chamados ativos de prioridade alta de qualquer departamento; os demais casos seguem a R3; R1 e R2 não mudam; vale só para a aula 4. Efeito: a U2 ficou com uma lista só e recebeu a decisão como entrada.

## Teste do corte
**Rodada 1 (aula 4).** U1 e U2 foram executadas em conversas novas (Sonnet 5.5, effort medium, menos de 1 minuto cada). As saídas atenderam aos critérios (U1: seis linhas conferidas com R1 e R2; U2: T1 e T6, na ordem) e a passagem bastou: cada linha da U2 tem "Ativo = sim" e "Prioridade = alta" na U1. Detalhes em `evidencias/aula-4/registro.md`.

**Lacunas dessa rodada (devolutiva do teste):** (1) os dois chamados da lista são da Oficina, então "qualquer departamento" não foi exercitado, e uma lista que mantivesse a R3 também passaria; (2) a U2 confia na U1 sem reconferir as regras.

**Correção.** Para a lacuna 1, o critério da U2 passou a exigir chamados de mais de um departamento quando a entrada os tem. Para a lacuna 2, entrou a amostra de duas linhas recalculadas. Para testar a correção, a U2 é executada de novo com uma entrada de teste que acrescenta o T7 (Laboratório, aberto, impacto 3, urgência 3: alta e ativo). O T7 é dado de teste, criado pelo aluno, e não existe em `regras.md`.

**Rodada 2 (reteste da U2):** a U2 devolveu T1, T6 e T7, na ordem, com o T7 do Laboratório incluído; a amostra recalculou T1 e T3 e os dois bateram com a U1. As duas lacunas foram corrigidas neste teste. Limites: uma execução, dado de teste criado pelo aluno, amostra de só duas linhas. Detalhes em `evidencias/reteste-u2/reteste-u2.md`.
