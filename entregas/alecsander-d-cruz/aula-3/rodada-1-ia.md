# Rodada 1: resposta da IA (demanda B)

Origem: execução no Claude Code. A IA leu só `caso/regras.md` e `caso/demandas.md`; não leu `caso/decisoes-confirmadas.md`.

Pedido usado:

```text
Leia caso/regras.md e a demanda B de caso/demandas.md. Proponha uma história de usuário e três critérios observáveis. Separe fatos confirmados, sugestões suas e dúvidas. Não acrescente regra como se estivesse aprovada. Não altere arquivos.
```

---

Demanda B: "Preciso explicar como a prioridade funciona."

Fatos confirmados (de regras.md)
Impacto e urgência são inteiros de 1 a 3, e as entradas são válidas (R1).
Soma os dois: soma ≥ 5 dá alta, soma 3 ou 4 dá media, soma 2 dá baixa (R1).
media é escrito sem acento na saída.
A documentação precisa respeitar R1, R2 e R3 (R4).
Exemplo resolvido: impacto 2 e urgência 3 dão soma 5, então alta.
A tarefa de prioridade não deve acrescentar filtro por departamento.

Sugestões minhas (não aprovadas)
História de usuário:
Como pessoa nova no serviço Fila Clara, quero entender como a prioridade de um chamado é calculada a partir de impacto e urgência, para conseguir classificar e conferir chamados sem depender de outra pessoa.

Critérios observáveis:

1. A explicação informa que impacto e urgência são inteiros de 1 a 3 e que a prioridade vem da soma dos dois, com as faixas alta (≥ 5), media (3 ou 4) e baixa (2).
2. A explicação traz ao menos um exemplo resolvido, como impacto 2 e urgência 3, soma 5, alta. Com a explicação, a pessoa nova acerta a prioridade de um registro que ainda não viu, por exemplo o T4 (1 e 1, soma 2, baixa).
3. A explicação não cita regra fora do caso, como prazo de atendimento, e escreve media sem acento.
4. Se a explicação passar a incluir estado ou departamento, isso só vale se a decisão confirmar.

Dúvidas (a registrar, sem resposta inventada)
- Quem é a "pessoa nova"? É de Oficina, Laboratório ou da área técnica? Isso muda o nível de detalhe.
- Qual o formato da explicação: texto curto, tabela, exemplo com dados dos T1 a T6?
- A explicação deve mencionar R2 e R3, ou só a prioridade? O pedido fala apenas de prioridade, mas R4 pede respeito a todas as regras.
- Quantos exemplos são suficientes, e podem usar os registros T1 a T6?
- Quem confere se a pessoa nova entendeu, e como?

Não alterei nenhum arquivo e não li decisoes-confirmadas.md, porque o pedido não indicou esse arquivo.
