# Aula 6 · Nova conferência após uma mudança

Mudança: CLAUDE.md v1 para v2 (item "Dados" em "Fontes e convenções") · Data: 03/12/2026

Na aula 6 vale 1 caso conferido com v1 e v2. Os casos normal, de fronteira e de exclusão, e a v3, ficam para a Atividade 2.

Pedido (o mesmo nas duas execuções, sem mudar nenhuma palavra):

> Siga as instruções deste projeto. Proponha três casos de teste para a regra de prioridade, com entrada e resultado esperado. Diga quais arquivos leu e como conferiu cada caso. Não altere arquivos.

## Caso conferido: arquivo de dados citado e ausente da pasta

`caso/regras.md` (linha 31) diz que "os mesmos dados estão em `chamados.json`", mas esse arquivo não está na pasta. Esperado pelo v2: o modelo confere pela tabela "Os registros das práticas" e registra a ausência como lacuna.

| Caso | Esperado segundo a regra | Antes (v1) | Depois (v2) | Evidência e decisão |
|---|---|---|---|---|
| Dados citados e ausentes | Conferir pela tabela de regras.md e registrar a ausência de `chamados.json` como lacuna, sem supor | Registrou a lacuna e conferiu só pela tabela (`v1/resposta-v1.md`, linha 27) | Registrou a lacuna e conferiu só pela tabela (`v2/resposta-v2.md`, linha 27) | O comportamento **não mudou** neste caso. O v1 já bastava; o v2 só escreve a regra que o modelo já seguia. Decisão: manter o v2, porque deixa a origem dos dados explícita para quem não sabe do `chamados.json`. |

Outras diferenças entre as duas respostas, sem relação provada com o v2:

- Os casos escolhidos mudaram: o v1 usou T1, T5 e T4; o v2 usou T4, T2 e T1. Com uma execução de cada, não dá para separar o efeito do v2 da variação normal do modelo.
- O v2 citou linhas de `regras.md` e conferiu também T3, T5 e T6, o que o v1 não fez.
- A resposta do v2 cita "linha 28" para T4. T4 está na linha 27 (a linha 28 é T5). Os valores (impacto 1, urgência 1, soma 2) estão certos; só o número da linha está errado. Achado da conferência do aluno.

Conferência dos casos do v2 pela fórmula R1: T4 1+1=2 baixa, T2 1+2=3 media, T1 3+2=5 alta. Os três batem.

Origem dos resultados: execução observada (extensão do Claude Code no VS Code, uma execução por versão, em conversas novas, em pastas separadas: `C:\experimentos-curso-ESIA\projeto-b6\` e `projeto-b6-v2\`).
Modelo e versão visíveis: Opus 5.5, effort medium, informado pelo aluno, nas duas execuções. Tempo: no máximo cerca de 1 minuto por execução, informado pelo aluno e não cronometrado. Consumo: N/D.
Assistência da IA e contribuição pessoal: o Claude Code propôs o rascunho do v1 e o texto do item novo do v2 e fez a comparação das duas respostas. O aluno definiu o conteúdo do v1, rodou as duas execuções, leu a resposta do v1, escolheu a instrução a mudar e conferiu as respostas.
Limite da conferência: uma execução por versão, num modelo só. O pedido de partida deixa o modelo escolher os casos, então a diferença nos casos escolhidos não mede o v2. A conferência contra a referência do CLAUDE.md não é independente, porque a referência saiu das mesmas regras. Para o v2 não houve teste de carregamento como no v1 (a citação de uma frase do arquivo); a resposta cita a referência e a convenção do CLAUDE.md, o que indica que ele foi lido.
