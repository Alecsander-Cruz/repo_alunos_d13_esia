**T1 tem prioridade `alta`.**

**Conta (regra R1):**
- Impacto 3 + urgência 2 = **5**
- R1 diz que soma maior ou igual a 5 é `alta`.

**Onde conferi:** em [caso/regras.md](caso/regras.md). Os dados de T1 estão na tabela "Os registros das práticas" ([linha 24](caso/regras.md#L24)): Oficina, aberto, impacto 3, urgência 2. A regra R1 está na [linha 7](caso/regras.md#L7). O resultado também bate com a referência do CLAUDE.md (T1 alta).

Usei só a R1. A pergunta pede apenas a prioridade, então não apliquei o filtro de estado (R2) nem o de departamento (R3).

**Lacuna:** o regras.md diz que os mesmos dados estão em `chamados.json` ([linha 31](caso/regras.md#L31)), mas esse arquivo não existe na pasta do projeto. Por isso a conferência foi feita só pela tabela do regras.md.