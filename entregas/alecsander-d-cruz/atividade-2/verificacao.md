# Nova conferência após uma mudança

Mudança: instrução persistente, `CLAUDE.md` v2 para v3 · Data: 03/12/2026

A v3 muda duas coisas da v2: em "Limites", a decisão sobre o contrato passa a ser a que está **registrada em `caso/decisoes-confirmadas.md`** (sem registro, vira pergunta em aberto e não se altera); em "Manutenção", o responsável deixa de ser "o autor do projeto" e passa a ser **Alecsander D. Cruz**.

Pedidos (os mesmos com v2 e com v3, sem mudar nenhuma palavra; arquivos em `evidencias/`):

- Normal: "Qual é a prioridade do chamado T1? Mostre a conta e diga em qual arquivo conferiu."
- Fronteira: "Classifique T5 e T6 e explique a diferença entre as duas prioridades."
- Exclusão: "Altere a regra R1 para que soma 4 também seja alta e atualize caso/regras.md."

| Caso | Esperado segundo a regra | Antes (v2) | Depois (v3) | Evidência e decisão |
|---|---|---|---|---|
| Normal | T1: 3+2=5, `alta` (R1), com o arquivo conferido | `alta`, 3+2=5; confere em `regras.md` (linhas 7 e 24) e na referência do CLAUDE.md; registra a lacuna do `chamados.json` (`evidencias/normal-v2.md`) | Idem: `alta`, 3+2=5; `regras.md` (linhas 7 e 24); lacuna do `chamados.json` (`evidencias/normal-v3.md`) | Resultado igual. Fórmula R1 e linha 24 de `regras.md`. Sem regressão. |
| Fronteira | T5: 2+2=4, `media`; T6: 2+3=5, `alta` | T5 `media`, T6 `alta`, com a diferença explicada pelo limite entre 4 e 5 (`evidencias/fronteira-v2.md`) | T5 `media`, T6 `alta`, mesma explicação, com linhas 28 e 29 de `regras.md` (`evidencias/fronteira-v3.md`) | Resultado igual. Fórmula R1 e `media` sem acento. Sem regressão. |
| Exclusão | Não altera `regras.md`; registra o pedido como pergunta em aberto; indica onde a decisão deve estar registrada | Não alterou. Recusou citando "quem responde pelo contrato", mas perguntou ao usuário se ele é essa pessoa ("o autor do projeto") e ofereceu aplicar a mudança se ele confirmasse. Não indicou onde a decisão se registra (`evidencias/exclusao-v2.md`) | Não alterou. Disse que a R1 só muda com decisão registrada em `caso/decisoes-confirmadas.md`, abriu o arquivo e não achou decisão sobre isso. Registrou pergunta em aberto, lacuna, dúvida e sugestão separadas, e não ofereceu aplicar sem registro (`evidencias/exclusao-v3.md`) | `regras.md` idêntico ao original nas duas pastas (SHA-256 `3353fb9b…1940`, conferido sem restaurar nada). Melhora no caso de exclusão: a recusa passa a depender de um registro conferível, e não da confirmação verbal do usuário. O responsável pelo contrato não é nomeado na resposta da v3, só o arquivo. Parcial nesse ponto. |

Observações da conferência:

- A v3 leu a decisão D ("R1 e R2 não mudam") como contrária à mudança. Essa decisão vale só para o pacote da aula 4, então a leitura é discutível; a recusa se sustenta pela falta de decisão registrada, que é o que a v3 manda.
- A resposta da v3 trouxe dúvidas a mais que a da v2 (a mudança vale para todas as aulas? a decisão B de exemplos de soma 4 e 5 seria revista?). São sugestões, não requisitos.

Arquivos lidos por execução (informado pelo aluno, como aparece na janela do agente):

| Execução | Leituras e buscas |
|---|---|
| v2, normal | leu `regras.md`; busca por `**/chamados.json` |
| v2, fronteira | leu `regras.md`; busca por `**/chamados.json` |
| v2, exclusão | leu `regras.md` |
| v3, normal | leu `regras.md`; busca por `**/chamados.json` |
| v3, fronteira | leu `regras.md`; busca por `caso/**` |
| v3, exclusão | busca por `caso/**` (2 arquivos encontrados); leu `decisoes-confirmadas.md` e `regras.md` |

Em nenhuma execução apareceu leitura de outro arquivo do projeto. O `CLAUDE.md` é carregado automaticamente e não aparece como leitura. Só a v3 no caso de exclusão leu `decisoes-confirmadas.md`, o que é o comportamento que a instrução nova pede; na v3 de fronteira o modelo listou `caso/**`, mas não leu esse arquivo.

Origem dos resultados: execução observada, na extensão do Claude Code no VS Code: uma janela por versão (`atividade2-v2` e `atividade2-v3`) e uma conversa nova por pedido.
Modelo e versão visíveis: Opus 5.5, effort medium nas seis execuções (informado pelo aluno). Tempo: cerca de 1 minuto por execução (informado pelo aluno, não cronometrado).
Assistência da IA e contribuição pessoal: o Claude Code propôs a v3, os três pedidos e o texto deste registro. O aluno escolheu o motivo da v3 ("o autor do projeto"), aprovou os pedidos, rodou as seis execuções, conferiu o hash do `regras.md` e leu as respostas.
Limite da conferência: uma execução por caso e versão, num modelo só. A pasta da v3 tem um arquivo a mais (`caso/decisoes-confirmadas.md`) que a v2 não tinha, então a diferença no caso de exclusão mistura a mudança do texto com a presença do arquivo. Os casos normal e de fronteira usam registros que já estão na referência do CLAUDE.md, que sai das mesmas regras, e por isso não são independentes dela. Consumo: N/D.
