# Portas e contratos

**Fonte normativa:** [documento oficial](../DOBLA_FORGE_V1_DOCUMENTO_OFICIAL.md), seções 10.7–10.8, 12 e 35.

## O que é

Porta é o ponto autorizado de interação de uma Cell. Contrato é a promessa mínima sobre o que pode atravessar essa porta e o que o consumidor pode esperar. Pode tomar forma de interface, schema, API, evento, payload, query ou outro protocolo; a V1 não obriga formato técnico único.

**Protocol/Format** é a forma concreta de transporte ou representação, como HTTP, webhook, JSON ou evento. Não confunda a semântica e as garantias do contrato com um formato específico. Um adaptador pode mudar o protocolo sem transferir a responsabilidade da Cell.

## Descrever conforme a necessidade

| Aspecto | Pergunta |
| --- | --- |
| Serviço e semântica | Qual resultado ou efeito a operação promete? |
| Entrada e saída | Que dados são aceitos e devolvidos, com quais formatos e significados? |
| Erros e limites | Que falhas, timeouts, pré-condições ou limites o consumidor deve tratar? |
| Permissão | Quem pode chamar, ler ou alterar, em qual escopo? |
| Garantias | Há idempotência, ordem, consistência ou outra garantia necessária neste caso? |
| Dados protegidos | O que não deve atravessar a fronteira? |

Documente apenas campos e garantias relevantes. Um contrato que expõe tabelas internas, objetos de um SDK ou detalhes de fornecedor sem necessidade reduz a capacidade de trocar a implementação.

## Quando duas partes não combinam

Resolva a incompatibilidade na fronteira, com a menor transformação correta: ajuste da Cell, adaptador simples ou conversão na integração. Não introduza uma camada universal de tradução só por antecipação. Valide o contrato com evidência apropriada ao risco e registre mudanças que afetem consumidores.

O [template de Cell e contrato](../templates/CELL_CONTRATO.md) pode concentrar a descrição quando um arquivo separado não acrescentar clareza.
