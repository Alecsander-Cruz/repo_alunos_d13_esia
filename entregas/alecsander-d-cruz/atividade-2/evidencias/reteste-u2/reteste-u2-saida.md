# U2 · Lista do papel supervisão

Chamados ativos (R2) e de prioridade alta (R1), de qualquer departamento (decisão D), na ordem da U1.

| ID | Departamento | Estado | Impacto | Urgência | Prioridade |
|---|---|---|---:|---:|---|
| T1 | Oficina | aberto | 3 | 2 | alta |
| T6 | Oficina | aberto | 2 | 3 | alta |
| T7 | Laboratório | aberto | 3 | 3 | alta |

## Amostra recalculada (duas linhas da U1, com R1 e R2)

| ID | Impacto + Urgência | Soma | Prioridade (R1) | Estado | Ativo (R2) | Confere com a U1? |
|---|---|---:|---|---|---|---|
| T1 | 3 + 2 | 5 | alta (≥ 5) | aberto | sim | sim |
| T3 | 3 + 3 | 6 | alta (≥ 5) | fechado | não | sim (fica fora da lista por não ser ativo) |

## Lacuna / observação

- O T7 está na `u1-saida.md`, mas é dado de teste acrescentado pelo aluno e não consta em `regras.md`. Foi mantido porque a entrada da U2 é a U1 e ele atende R1 e R2. Quem confere deve decidir se o T7 fica ou sai.

## Como conferir cada critério

1. **Só ativos e alta:** na `u1-saida.md`, filtrar Ativo = sim e Prioridade = alta. Resultado esperado: T1, T6, T7.
2. **Nenhum que atenda fica de fora:** T3 (alta, mas fechado), T2 e T5 (media) e T4 (baixa) estão corretamente excluídos. Os demais da U1 estão todos na lista.
3. **Nenhum inventado ou alterado:** comparar linha a linha ID, departamento, estado, impacto e urgência com a U1. Todos são idênticos.
4. **Ordem preservada:** T1, T6, T7 aparecem na mesma ordem relativa da U1.
5. **Qualquer departamento:** a lista tem Oficina (T1, T6) e Laboratório (T7), conforme a decisão D.
6. **Amostra:** refazer as contas da tabela acima com R1 e R2 de `regras.md`.
