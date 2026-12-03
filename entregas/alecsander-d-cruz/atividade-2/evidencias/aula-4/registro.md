# Aula 4 · Registro do teste do corte

## Execução

| Unidade | Modelo | Pasta | Entrada | Saída | Tempo |
|---|---|---|---|---|---|
| U1 | Sonnet 5.5, effort medium | `C:\experimentos-curso-ESIA\experimento-aula4\u1\` | `regras.md`, `unidade-u1.md`, pedido de partida | `u1-saida.md` | até cerca de 1 min (informado pelo aluno, não cronometrado) |
| U2 | Sonnet 5.5, effort medium | `C:\experimentos-curso-ESIA\experimento-aula4\u2\` | `u1-saida.md`, `decisao-d.md`, `unidade-u2.md`, pedido de partida | `u2-saida.md` | até cerca de 1 min (informado pelo aluno, não cronometrado) |

Cada unidade rodou numa conversa nova, com o pedido de partida da prática. Consumo: N/D, a conta não mostrou. A pasta foi movida depois da execução, de `C:\` para `C:\experimentos-curso-ESIA\`.

Adaptação da prática: a decomposição e a execução foram feitas pela mesma pessoa, e não por outro grupo. As unidades foram executadas só com o texto escrito, sem explicação oral, como pede o teste do corte.

## Conferência das saídas

Conferência feita pelo aluno com apoio do Claude Code (Opus 5.5), comparando com `caso/regras.md` e com a seção D de `caso/decisoes-confirmadas.md`.

**U1:** as seis linhas atendem ao critério. Somas 5, 3, 6, 2, 4 e 5; prioridades alta, media, alta, baixa, media e alta (R1); só T3 inativo, por estar fechado (R2); ordem T1 a T6; departamento, estado, impacto e urgência iguais aos registros.

**U2:** a lista tem T1 e T6, na ordem de entrada. T3 é alta, mas está fechado, e ficou fora. T2, T4 e T5 não são alta e ficaram fora. Nenhum chamado inventado ou alterado.

## Passagem: bastou

O `u1-saida.md` que a U2 recebeu é idêntico ao que a U1 produziu (conferido por comparação de arquivos). A U2 declarou "Lacunas de dependência: nenhuma" e usou as colunas Prioridade e Ativo da U1 para filtrar. O critério que mostrou que a passagem bastou: cada linha da saída da U2 tem "Ativo = sim" e "Prioridade = alta" na linha de mesmo ID do `u1-saida.md`, e nenhum chamado com essas duas marcas ficou de fora.

## Comentários do modelo (resumo)

- **U1:** indicou como conferir cada critério. Não encontrou lacuna. Disse que não abriu `chamados.json`, citado em `regras.md`, porque a unidade só pedia `regras.md` e o arquivo não estava na pasta.
- **U2:** não encontrou lacuna. Disse que não conferiu R1 e R2 no texto original, porque `caso/decisoes-confirmadas.md` e `regras.md` não estavam na pasta, e confiou na classificação da U1. Explicou que os dois chamados são da Oficina porque são os únicos ativos de prioridade alta, e não por filtro de departamento.

## Limites do teste

1. **"Qualquer departamento" não foi exercitado.** Os dois chamados ativos de prioridade alta são da Oficina. Uma lista que mantivesse a R3 para alguém da Oficina daria o mesmo resultado. Um caso com chamado ativo e de prioridade alta do Laboratório separaria as duas situações.
2. **A U2 depende da U1 sem conferir as regras.** Pela passagem definida, a U2 não lê `regras.md`. Se a U1 errasse uma prioridade, a U2 repetiria o erro. Neste teste a U1 acertou, mas a conferência da U1 é a única barreira.
3. **Uma execução de cada unidade, num modelo só.** Não mostra variação entre tentativas nem entre modelos.
