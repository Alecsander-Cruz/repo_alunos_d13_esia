# Aula 2 · Registro (técnicas A, B e C)

Escrito para: o próprio aluno e o professor conferirem a contagem.

## Gabarito usado

Aplicação da política da equipe (guia-interativo.html, linhas 404 e 430-449), feita por mim e não oficial. Acerto conta só a **prioridade**. Quando a prioridade acerta mas o par impacto+urgência não bate, anoto como "motivo diferente".

| ID | prioridade | impacto+urgência |
|---|---|---|
| D1 | alta | 3+3 |
| D2 | baixa | 1+1 |
| D3 | baixa | 1+1 |
| D4 | media | 2+1 |
| D5 | alta | 3+3 |
| D6 | baixa | 1+1 |
| D7 | alta | 2+3 |
| D8 | media | 2+2 |

## Acertos por tentativa

| Técnica | Tentativa | Modelo | Acertos (de 8) | Erros (prioridade) | Motivo diferente | Chamadas | Tempo | Consumo |
|---|---|---|---|---|---|---|---|---|
| A | 1 | Sonnet 5.5 | 8 | nenhum | D4, D5 e D7 | 1 | < 1 min | N/D |
| A | 2 | Sonnet 5.5 | 6 | D6, D8 | D4, D5 e D7 | 1 | < 1 min | N/D |
| A | 3 | Opus 5.5 | 5 | D2, D6, D8 | D4 e D7 | 1 | < 1 min | N/D |
| A | 4 | Opus 5.5 | 5 | D2, D6, D8 | D4 e D7 | 1 | < 1 min | N/D |
| B | 1 | Sonnet 5.5 | 8 | nenhum | D7 | 1 | < 1 min | N/D |
| B | 2 | Sonnet 5.5 | 8 | nenhum | D4 (urgência 2 em vez de 1) e D7 | 1 | < 1 min | N/D |
| B | 3 | Opus 5.5 | 8 | nenhum | D7 | 1 | < 1 min | N/D |
| B | 4 | Opus 5.5 | 8 | nenhum | D7 | 1 | < 1 min | N/D |
| C (final) | 1 | Sonnet 5.5 | 7 | D6 | D5 e D7 | 2 | < 2 min | N/D |
| C (final) | 2 | Sonnet 5.5 | 7 | D6 | D5 e D7 | 2 | < 2 min | N/D |
| C (final) | 3 | Opus 5.5 | 7 | D8 | D5 e D7 | 2 | < 2 min | N/D |
| C (final) | 4 | Opus 5.5 | 6 | D6, D8 | D5 e D7 | 2 | < 2 min | N/D |

- **Tempo:** o aluno informou "menos de 1 minuto para cada chamada". Não foi cronometrado, então vale como limite superior. Em C, o limite soma as duas chamadas.
- **Consumo:** N/D, porque a conta não mostrou.
- **Chamadas:** em C são 2, turno 1 e turno 2 na mesma conversa. A linha "final" é a versão do turno 2.
- **Motivo diferente:** lista os IDs em que a prioridade bate, mas o par impacto+urgência não bate com o gabarito. Os erros de prioridade ficam na coluna anterior.

### Rascunho e versão final de C

| Tentativa | Acertos no rascunho | Acertos na versão final | O que a revisão mudou |
|---|---|---|---|
| 1 · Sonnet | 7 (erro D6) | 7 (erro D6) | nada |
| 2 · Sonnet | 6 (erros D6, D8) | 7 (erro D6) | D8 corrigido; D5 e D7 mudaram o par sem mudar a prioridade |
| 3 · Opus | 5 (erros D2, D6, D8) | 7 (erro D8) | D2 e D6 corrigidos |
| 4 · Opus | 7 (erro D6) | 6 (erros D6, D8) | D8 piorou: estava media (certo) e virou alta (errado) |

Soma dos rascunhos: 25 acertos. Soma das versões finais: 27. A revisão corrigiu 3 erros (D8 na tentativa 2, D2 e D6 na tentativa 3) e criou 1 (D8 na tentativa 4), líquido +2.

## Diferença entre tentativas

- **A:** de 5 a 8 acertos. Sonnet 8 e 6; Opus 5 e 5. D6 e D8 erraram em 3 de 4; D2 errou em 2 de 4, sempre no Opus.
- **B:** 8 de 8 nas quatro tentativas. A única variação é de motivo: D4 saiu com urgência 2 em uma tentativa (Sonnet 2), enquanto as outras três deram 1.
- **C (final):** 6 e 7 acertos. Sonnet 7 e 7; Opus 7 e 6.
- **Entre técnicas:** B acertou a prioridade de todos os casos em todas as tentativas. A errou a prioridade em 3 das 4 tentativas e C errou nas 4, sempre em D2, D6 ou D8.

## Observações

- A primeira rodada de B foi substituída pela nova, conforme a instrução do aluno. Os dados antigos não entram na contagem.
- O aluno conferiu que cada tabela de B vem de uma janela diferente.
- O impacto de D7 saiu 3 em quase todas as tentativas, e o gabarito dá 2. A prioridade (alta) bate, mas o motivo não.
- Condição: 2 modelos (Sonnet e Opus), 2 tentativas cada, em A, B e C. Effort medium em todas.
- O aluno confirmou que os modelos leram apenas o `entrada.md`, na pasta `C:\experimentos-curso-ESIA\experimento-aula2\`. Nenhuma tentativa está contaminada. As pastas dos experimentos foram movidas depois da execução, de `C:\` para `C:\experimentos-curso-ESIA\`.
- As tabelas de C estão em `C:\experimentos-curso-ESIA\experimento-aula2\tabelas-tec-C.md` e foram copiadas para `respostas.md`. As saídas do guia (Opus, 06/11/2026) não entram na contagem.

## Escolha de técnica

**Técnica B (pedido com exemplos).** Escolha do aluno, confirmada em 02/12/2026.

- **Acertos (prioridade, de 8):** B acertou 8 nas quatro tentativas. A foi de 5 a 8. C, na versão final, foi de 6 a 7.
- **Diferença entre tentativas:** B não variou em prioridade. A e C variaram.
- **Chamadas:** A e B usam 1 chamada. C usa 2 e não superou B. A revisão de C também errou: no Opus 4, D8 estava certo e a revisão o estragou.
- **Tempo:** menos de 1 minuto por chamada, então menos de 1 min em B e menos de 2 min em C. Consumo N/D.
- **Custo de B:** 620 caracteres a mais no pedido, e os exemplos precisam ser conferidos quando a política mudar.

**Quando B não ajuda:** quando o caso está fora do que os exemplos cobrem (um exemplo só ajuda no que mostra), ou quando a regra muda e os exemplos ficam desatualizados. Nesses casos, escrever a regra no pedido vale mais que mais exemplos.

**Limite do experimento:** quatro tentativas por técnica e um caso fácil (uma regra e oito chamados). Tempo é limite superior informado, consumo é N/D, e o gabarito é a minha aplicação da política.
