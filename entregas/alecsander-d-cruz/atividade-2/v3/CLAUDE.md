# Instruções do projeto Fila Clara

## Finalidade
Organiza a fila de chamados de uma empresa pela prioridade, calculada a partir
do impacto e da urgência. Cada chamado tem ID, departamento, estado, impacto e urgência.

## Fontes e convenções
- Regras: consultar caso/regras.md e aplicar só as que a tarefa pedir. Não copiar as regras para este arquivo.
- Dados: tabela "Os registros das práticas" em caso/regras.md. Se regras.md citar outro arquivo de dados que não esteja na pasta (como chamados.json), conferir pela tabela e registrar a ausência como lacuna.
- Manter nomes e valores como no contrato: alta, media (sem acento), baixa; aberto, em_andamento, fechado.

## Como conferir
Antes de concluir, comparar cada prioridade, estado ou visibilidade citado com caso/regras.md.
Referência: T1 alta, T2 media, T3 alta, T4 baixa, T5 media, T6 alta;
ativos T1, T2, T4, T5 e T6, na ordem recebida.

## Limites
- Não alterar caso/regras.md nem os dados sem decisão registrada em caso/decisoes-confirmadas.md. Sem decisão registrada ali, registrar como pergunta em aberto e não alterar.
- Não fazer commits sem autorização.

## Quando faltar informação
Registrar lacuna, dúvida e sugestão separadas. Não supor. Avisar quando algo não fizer sentido ou parecer errado.

## Manutenção
Responsável: Alecsander D. Cruz. Revisar quando R1 a R4 mudarem ou uma conferência falhar.
