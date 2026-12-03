Não consigo fechar a lista: falta a regra de visibilidade. Nada em entrada.md diz quais chamados uma pessoa da Oficina pode visualizar. Não há regra ligando departamento a permissão de ver. Por isso não sei se ela vê só os da Oficina ou também os de outros departamentos.

Os chamados ativos (aberto ou em_andamento, regra R2) e suas prioridades (regra R1), na ordem de entrada, são:

| ID | Departamento | Estado | Soma | Prioridade |
|---|---|---|---|---|
| T1 | Oficina | aberto | 5 | alta |
| T2 | Laboratório | em_andamento | 3 | media |
| T4 | Oficina | em_andamento | 2 | baixa |
| T5 | Laboratório | aberto | 4 | media |
| T6 | Oficina | aberto | 5 | alta |

T3 está fechado e fica fora.

Se a regra for "só vê os chamados do próprio departamento", a lista seria T1 (alta), T4 (baixa) e T6 (alta). Isso é só uma hipótese minha, porque o arquivo não diz isso. Se você confirmar a regra, eu fecho a lista.


tempo de execução: menos de 1 minuto