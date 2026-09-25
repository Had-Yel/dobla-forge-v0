# Commands

**Fonte normativa:** [documento oficial](../DOBLA_FORGE_V0_DOCUMENTO_OFICIAL.md), seções 15 e 17. A V0 define a gramática conceitual e o papel de alguns Commands; não inclui parser completo.

## O que é

Command é uma operação formal do Forge iniciada por `/`. A forma conceitual é `/<command> <target> <parameters> <modifiers>`. Nova linha encerra o Command, e `::` separa Command de instrução natural na mesma linha. Parâmetros e modificadores são palavras simples, sem `--flag` como convenção primária.

## Autoridade e limites

O modificador `force` é reservado à ação humana. Ele força execução dentro do que já é permitido; não concede autorização, não amplia Empower e não ultrapassa Security.

Os Security Commands definidos conceitualmente são:

| Command | Função |
| --- | --- |
| `/kill` | Interromper emergencialmente o alvo autorizado; não implica apagar ou desfazer. |
| `/restrict` | Conter capacidade, conexão, ferramenta ou escrita; não eleva autoridade. |
| `/supervision` | Observar e reconstruir atividade autorizada; evidência sensível fica em domínio protegido por padrão. |

Esses nomes e significados não afirmam que exista um mecanismo executável nesta pasta. Cada projeto só implementa o que seu risco e sua operação justificarem, com alvo, autorização e efeitos claros.
