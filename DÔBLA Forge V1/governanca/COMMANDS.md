# Commands

**Fonte normativa:** [documento oficial](../DOBLA_FORGE_V1_DOCUMENTO_OFICIAL.md), seções 15 e 17. A V1 define a gramática conceitual e o papel de alguns Commands; não inclui parser completo.

## O que é

Command é um mecanismo formal de invocação iniciado por `/`. Pode acionar uma Skill, um Subset, um Workflow ou uma ação permitida; não é sinônimo deles. A forma conceitual é `/<command> <target> <parameters> <modifiers>`. Nova linha encerra o Command, e `::` separa Command de instrução natural na mesma linha. Parâmetros e modificadores são palavras simples, sem `--flag` como convenção primária.

**Skill** é capacidade ou procedimento reutilizável. **Subset** é o nome DÔBLA para prompt ou fragmento de orientação reutilizável. **Hook** dispara uma ação ou verificação em evento do ciclo de vida. Todos devem declarar efeito e limites; nenhum amplia Empower automaticamente. Um [template de Skill](../templates/SKILL.md) e um [template de Subset](../templates/SUBSET.md) são pontos de partida opcionais.

## Autoridade e limites

O modificador `force` é reservado à ação humana. Ele força execução dentro do que já é permitido; não concede autorização, não amplia Empower e não ultrapassa Security.

Os Security Commands definidos conceitualmente são:

| Command | Função |
| --- | --- |
| `/kill` | Interromper emergencialmente o alvo autorizado; não implica apagar ou desfazer. |
| `/restrict` | Conter capacidade, conexão, ferramenta ou escrita; não eleva autoridade. |
| `/supervision` | Observar e reconstruir atividade autorizada; evidência sensível fica em domínio protegido por padrão. |

Esses nomes e significados não afirmam que exista um mecanismo executável nesta pasta. Cada projeto só implementa o que seu risco e sua operação justificarem, com alvo, autorização e efeitos claros.
