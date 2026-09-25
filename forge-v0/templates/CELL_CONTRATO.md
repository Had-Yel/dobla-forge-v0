# [Nome da Cell] — responsabilidade e contrato

> Template opcional para uma capacidade que realmente tenha responsabilidade e fronteira próprias. Uma tabela, SDK, Edge Function ou banco não vira Cell por existir. Referência normativa: [DÔBLA Forge V0](../../DOBLA_FORGE_V0_DOCUMENTO_OFICIAL.md).

## Identidade e fronteira

- Projeto e contexto:
- Responsabilidade principal e motivo para existir como Cell:
- O que está dentro da fronteira:
- O que permanece fora e é responsabilidade de outra parte:
- Implementação atual (informativa e substituível quando viável):

## Serviços e portas

| Porta/serviço | Quem usa | Entrada e semântica | Saída/efeito | Erros e limites | Permissão necessária |
| --- | --- | --- | --- | --- | --- |
| [nome] | [consumidor] | [contrato mínimo] | [resultado] | [falha prevista] | [escopo] |

- Contratos existentes ou schemas vinculados:
- Dados que não atravessam esta fronteira:
- Source of Truth dos estados envolvidos:
- Comportamento em indisponibilidade e contenção de falhas:
- Evidência de validação do contrato:

## Se esta Cell for um Agent

- Objetivo e decisões que pode tomar dentro de sua função:
- Ferramentas e recursos acessíveis:
- **Empower explícito**, se concedido: quem concedeu, capacidades adicionais, escopo, prazo, ações permitidas/proibidas e referência da autorização:
- Condições de parada e escalonamento humano:
- Observabilidade, validação de ações e recuperação:

Apague esta seção quando não houver Agent. Sem concessão explícita, a existência do Agent não amplia sua autoridade.
