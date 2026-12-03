Chamados ativos da Oficina que a pessoa pode visualizar, na ordem de entrada:

| ID | Prioridade |
|---|---|
| T1 | alta |
| T4 | baixa |
| T6 | alta |

Como cheguei a isso:
- **R3:** só valem os chamados do departamento Oficina, ou seja, T1, T3, T4 e T6.
- **R2:** T3 está fechado e sai. Ficam T1 (aberto), T4 (em_andamento) e T6 (aberto), na ordem original.
- **R1:** a prioridade vem da soma de impacto e urgência.
  - T1: 3+2 = 5, alta.
  - T4: 1+1 = 2, baixa.
  - T6: 2+3 = 5, alta.

Não faltou nenhuma regra.

tempo de execução: menos de 1 minuto