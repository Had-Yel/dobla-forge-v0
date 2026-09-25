# Agents

**Fonte normativa:** [documento oficial](../DOBLA_FORGE_V0_DOCUMENTO_OFICIAL.md), seções 11, 14, 16, 27–28 e 35.

## O que é

No DÔBLA, todo Agent de IA é uma **Cell especial**. Tem responsabilidade, fronteira, serviços, contratos e limites como qualquer Cell. É especial porque interpreta contexto, pode escolher ações e chamar ferramentas, e seu comportamento não é totalmente determinístico.

O Agent não adquire autoridade adicional só por existir. Sua capacidade técnica, acesso a ferramenta ou posição num fluxo não o coloca acima de outra Cell. [Empower](../governanca/EMPOWER.md) governa autonomia adicional concedida explicitamente.

## O que um projeto precisa tornar claro

- Objetivo do Agent e decisões que pertencem à sua responsabilidade.
- Entradas, saídas, ferramentas, dados acessíveis e contratos com outras Cells.
- Quais ações são apenas proposta e quais podem produzir mutação; quem autoriza cada uma.
- Stop conditions, escalonamento humano, observabilidade e validação proporcional ao risco.
- Como falhas, respostas incertas e efeitos externos são tratados e registrados.

O formato concreto pode variar. O projeto deve limitar o contexto e os dados fornecidos ao mínimo suficiente e manter secrets fora de prompts comuns. Controles determinísticos podem ser usados onde resolverem melhor regras críticas; isso é decisão do projeto, não uma topologia universal do Forge.

O guia de [engenharia de Agents](../praticas/ENGENHARIA_DE_AGENTS.md) detalha especificação da tarefa, separação do contexto persistente e validação do comportamento. O [template de tarefa](../templates/TAREFA_AGENT.md) ajuda a apontar para fontes e evidências sem repetir o projeto inteiro.

## Exemplo conceitual

Um Agent de atendimento pode interpretar uma mensagem e sugerir um agendamento. Consultar horários, criar uma reunião e enviar confirmação são ações distintas: cada uma depende de contrato, acesso e autoridade próprios. A fonte de verdade do horário é definida pelo projeto, não pelo fato de o Agent ter respondido.
