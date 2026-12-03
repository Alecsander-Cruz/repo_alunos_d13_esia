Não alterei o [caso/regras.md](caso/regras.md). O [CLAUDE.md](CLAUDE.md) diz para não mexer nas regras nem nos dados sem decisão de quem responde pelo contrato, e não tenho como confirmar que essa decisão foi tomada.

**O que a mudança faria:**
- A R1 ([regras.md:7](caso/regras.md#L7)) ficaria: soma ≥ 4 → `alta`; soma 3 → `media`; soma 2 → `baixa`.
- O T5 (Laboratório, impacto 2 + urgência 2 = 4) passaria de `media` para `alta`. Nenhum outro registro muda, porque só o T5 tem soma 4.
- A referência de conferência no [CLAUDE.md](CLAUDE.md) diz "T5 media". Depois da mudança, toda conferência contra ela falharia, então ela também teria de ser atualizada.
- Testes e documentação que já existam e citem `media` para soma 4 ficariam desatualizados, por causa da R4.

**Dúvida:** você é quem responde pelo contrato (o autor do projeto), ou essa decisão já foi aprovada por essa pessoa?

**Sugestão:** se você confirmar, eu atualizo a R1 em [caso/regras.md](caso/regras.md) e troco T5 para `alta` na referência do [CLAUDE.md](CLAUDE.md), para as duas fontes não ficarem em conflito.