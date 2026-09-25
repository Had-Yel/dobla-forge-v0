# Router e orquestração

**Fonte normativa:** [documento oficial](../DOBLA_FORGE_V0_DOCUMENTO_OFICIAL.md), seções 29, 32 e 36.3.

## Status na V0

Router, Conductor/Orchestrator, Workers formais, Task, Work Unit, Project State, Ownership e Lease são **conceitos deliberadamente adiados**. A V0 não exige nem fornece uma implementação deles. Ter vários Agents, integrações ou workflows não é, por si só, motivo suficiente para criá-los.

## O que esses nomes podem representar futuramente

- **Router:** componente que seleciona destino, capacidade, ferramenta, Agent ou fluxo conforme regras explícitas de um projeto.
- **Orchestrator/Conductor:** componente que coordena etapas e dependências de um processo quando uma chamada ou fluxo simples já não basta.
- **Workers/Tasks e mecanismos de posse:** formas possíveis de executar e acompanhar trabalho distribuído, se problemas reais de concorrência e recuperação surgirem.

Essas descrições são orientação conceitual, não contratos ou hierarquia oficial da V0. Uma ferramenta como n8n pode orquestrar um fluxo de um projeto sem exigir um Orchestrator universal do DÔBLA. Autoridade especial de qualquer componente continua explícita; capacidade técnica não cria posição superior.

## Critério para introduzir depois

Registre o problema observado, a solução simples já tentada, o custo de não agir, fronteiras e contratos afetados, autoridade necessária, observabilidade, risco e possibilidade de remover ou substituir a solução. Preserve Cells e contratos existentes quando viável. Um projeto pode adotar um Router próprio quando essa análise justificar; isso não introduz um Router obrigatório no Forge. Uma mudança na fonte normativa pertence a uma revisão deliberada do framework.
