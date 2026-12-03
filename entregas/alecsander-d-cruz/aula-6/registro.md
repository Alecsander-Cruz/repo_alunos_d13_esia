# Aula 6 · Registro: um CLAUDE.md que o colega segue e confere

- Nome: Alecsander D. Cruz
- Dupla ou grupo: individual. O "colega" foi uma conversa nova do Claude Code, aberta numa janela do VS Code dentro de `C:\experimentos-curso-ESIA\projeto-b6\`, sem o contexto da sessão de trabalho.
- Modelo exibido no Claude Code: Opus 5.5, effort medium (informado pelo aluno). O mesmo modelo será usado na execução do v2.
- Origem dos resultados: execução (extensão do Claude Code no VS Code).
- Tempo: cerca de 1 minuto para a execução do teste do v1 (informado pelo aluno, não cronometrado). Consumo: N/D.

## 1. O que produzi e qual foi a minha parte

`v1/CLAUDE.md`, `v1/resposta-v1.md` (resposta do colega ao pedido de partida), `v2/CLAUDE.md` e `historico.md`. O Claude Code propôs o rascunho do v1 e do item novo do v2 a partir das minhas respostas; eu defini a finalidade, a fonte, as convenções, os limites, ajustei a seção de informação faltante e escolhi a instrução a mudar no v2.

## 2. O que conferi

| Critério | Evidência | Passou? |
|---|---|---|
| O v1 tem a fonte da regra, 1 limite e 1 forma de conferir | `v1/CLAUDE.md`: caso/regras.md; não alterar regras.md nem os dados; comparar cada valor com regras.md | Sim |
| O CLAUDE.md foi carregado na conversa do colega | O modelo citou, sem abrir arquivo, a última frase da seção Manutenção: "Revisar quando R1 a R4 mudarem ou uma conferência falhar." O `/memory` mostrou "No memories saved for this project yet", que se refere à memória automática, e não ao CLAUDE.md | Sim, pela citação |
| O colega seguiu o v1 | Leu CLAUDE.md e caso/regras.md; não alterou nem criou arquivos; usou `media` sem acento; conferiu cada caso; separou lacuna, dúvida e sugestão | Sim |
| Uma instrução que o colega não conseguiu conferir | `chamados.json`, citado em regras.md, não estava na pasta; o colega conferiu só pela tabela de regras.md (`v1/resposta-v1.md`, linha 27) | Sim, 1 achado |
| O v2 muda essa instrução | `v2/CLAUDE.md`: item "Dados" em "Fontes e convenções" | Sim |
| O CLAUDE.md não tem informação temporária | Nenhum prazo nem tarefa do dia nos dois arquivos | Sim |
| 1 caso com resultado em v1 e em v2 | `verificacao.md`: o mesmo pedido rodou com v1 e v2 (Opus 5.5, medium). O comportamento diante do `chamados.json` ausente não mudou: as duas versões registraram a lacuna e conferiram pela tabela | Sim |

## 3. O que o colega encontrou e o que mudei

O colega registrou como lacuna o `chamados.json` ausente e conferiu só pela tabela de regras.md. No v2, o item "Dados" diz que os dados estão nessa tabela e que um arquivo de dados citado e ausente vira lacuna, com a conferência feita pela tabela.

Limite da conferência do v1: a conferência 3 da resposta (linha 23) compara os resultados com a referência do próprio CLAUDE.md. Essa referência (T1 a T6) saiu das mesmas regras, então não é uma conferência independente: se as regras e a referência estivessem erradas juntas, ela não acusaria.

## 4. Minha resposta

De acordo com as execuções feitas na atividade uma pessoa nova consegue sim seguir as instruções e conferir se as seguiu corretamente. Tanto v1 e v2 mostraram isso, pelo menos nas execuções que foram feitas. Na execução feita por mim, em outra sessão, o colega seguiu todas as instruções do V1 e foi possível conferir cada uma pela resposta; o achado do `chamados.json` mostra uma instrução que não dava para conferir só com o v1; os limites são a conferência 3 não independente e uma execução só.
