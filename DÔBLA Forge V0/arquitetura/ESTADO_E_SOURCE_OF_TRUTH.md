# Estado e Source of Truth

**Fonte normativa:** [documento oficial](../DOBLA_FORGE_V0_DOCUMENTO_OFICIAL.md), seções 13, 19 e 35.

## O que é

Estado é informação mutável relevante, como atendimento aberto, agendamento confirmado ou configuração vigente. Cada dado importante precisa de uma fonte de verdade identificável. **O projeto define essa autoridade por domínio de dado.** O Forge não escolhe um banco ou fornecedor universal.

Dados internos de uma Cell podem permanecer privados. Quando várias Cells precisam de um dado, o acesso ocorre pela forma autorizada pelo projeto; uso compartilhado não implica autoridade compartilhada.

## Como registrar em um projeto

| Domínio de dado | Autoridade operacional | Quem altera | Quem consulta | Espelho ou cópia |
| --- | --- | --- | --- | --- |
| [ex.: agendamento] | [sistema definido pelo projeto] | [ator autorizado] | [consumidores] | [se houver] |

Para cada linha, deixe claro como conflitos e atrasos de sincronização são tratados quando isso importar. Uma cópia derivada não se torna autoridade só porque está disponível em outro sistema.

## Estado operacional e técnico

O Git, quando adotado, registra estado **técnico versionado**: código, contratos e documentação. Isso não faz do repositório autoridade automática sobre reuniões, leads, pagamentos ou outros dados operacionais externos. [Log e checkpoint](../operacao/RASTREABILIDADE.md) também têm funções diferentes da Source of Truth do dado.

Para uma tarefa concreta, pergunte qual fonte responde a cada questão: revisão do código, versão ativa no ambiente, dado operacional atual, decisão vigente no arquivo master ou sequência histórica no log. Se as fontes discordarem, registre a divergência e verifique sua causa antes de usar uma cópia como prova do estado atual.
