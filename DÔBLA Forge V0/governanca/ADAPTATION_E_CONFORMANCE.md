# Adaptation e Conformance

**Fonte normativa:** [documento oficial](../DOBLA_FORGE_V0_DOCUMENTO_OFICIAL.md), seções 21–22 e 35.

## Adaptation

Adaptation é o registro de uma exceção ou adaptação **intencional** de um default do Forge num contexto definido: organização, cliente, projeto, branch, ambiente ou outro escopo justificável. Quando relevante, registra regra adaptada, motivo, escopo, autor, data e impacto.

Ela pode mudar a forma de aplicar uma convenção; não elimina princípios-base como autoridade explícita, contratos nas interações entre Cells ou proteção de secrets. Não é necessário criar um arquivo separado para cada adaptação; uma seção no documento principal do projeto pode bastar.

Se uma regra aprendida no projeto funcionar melhor que um default do Forge, registre a regra local vigente, o problema e a causa, as condições e limites, a validação e como as invariantes foram preservadas ou tratadas. Essa regra passa a orientar **aquele projeto** no escopo declarado; não atualiza o Forge nem os outros projetos.

## Conformance

Conformance observa se o estado do projeto é coerente com os princípios e regras aplicáveis. Antes de apontar divergência, considera Adaptations válidas. Pode detectar, explicar e recomendar; não move, renomeia ou altera elementos automaticamente sem autoridade apropriada.

## Aplicação prática

1. Identifique o princípio ou default relevante no [documento oficial](../DOBLA_FORGE_V0_DOCUMENTO_OFICIAL.md).
2. Confira o contexto real do projeto e as Adaptations registradas.
3. Descreva a divergência com evidência, impacto e recomendação proporcional.
4. Registre a decisão do projeto. Uma regra nova do Forge exige revisão da fonte normativa, não apenas do relatório de Conformance.
