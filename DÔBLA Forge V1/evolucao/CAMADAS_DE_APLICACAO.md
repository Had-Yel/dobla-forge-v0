# Sete Camadas de Aplicação

**Fonte normativa:** [documento oficial](../DOBLA_FORGE_V1_DOCUMENTO_OFICIAL.md), seção 39. Este roteiro organiza auditoria e progressão; os conceitos detalhados continuam nas áreas indicadas. Camada é nível de análise, não pasta obrigatória nem tecnologia a instalar.

## Como ler o modelo

1. Prompt Engineering
2. Context Engineering
3. Agent Architecture
4. Harness Engineering
5. Multi-Agent Architecture
6. Loop Engineering
7. Graph Engineering

A sequência ajuda a investigar dependências e maturidade. **Loop e Graph são complementares**: um Loop pode existir sem Graph e um Graph pode conter Loops. Um projeto pode parar na menor combinação que resolva seu problema. O Forge documenta todas as sete camadas e orienta a progressão Multi-Agent sem exigi-la de todos os projetos.

## Mapa de responsabilidade

| Camada | Pergunta principal | Guia responsável | Evidência possível |
| --- | --- | --- | --- |
| 1. Prompt | A tarefa tem objetivo, restrições, fontes e aceite claros? | [Engenharia de Agents](../praticas/ENGENHARIA_DE_AGENTS.md) | Prompt ou template versionado e resultado observado |
| 2. Context | O contexto correto é localizável e carregado sob demanda? | [Contexto e conhecimento](../arquitetura/CONTEXTO_E_CONHECIMENTO.md) e [ciclo de tarefa](../praticas/CICLO_DE_TAREFA_E_CONTEXTO.md) | Fonte canônica, índice, log e consulta específica |
| 3. Agent | Responsabilidade, contrato, Tools e limites do Agent estão claros? | [Agents](../arquitetura/AGENTS.md) e [Cells](../arquitetura/CELLS.md) | Contrato, configuração e execução controlada |
| 4. Harness | Ambiente, permissions, guias e feedback sustentam a execução? | [Harness e Sensors](../praticas/HARNESS_E_SENSORES.md), [Security](../operacao/SECURITY.md) e [Empower](../governanca/EMPOWER.md) | Testes, permissões e sinais de falha |
| 5. Multi-Agent | Uma responsabilidade justifica outro Agent e coordenação explícita? | [Orquestração](ROUTER_E_ORQUESTRACAO.md) | Contratos, handoff e efeitos observados |
| 6. Loop | Repetição ou convergência exigem ciclo com parada e limites? | [Loops e Graphs](LOOPS_E_GRAFOS.md) | Condição de parada, tentativas e progresso |
| 7. Graph | Ramificações e dependências justificam nós e transições explícitos? | [Loops e Graphs](LOOPS_E_GRAFOS.md) | Fluxo, estados e testes dos caminhos |

[Spec-Driven Development](../praticas/DESENVOLVIMENTO_ORIENTADO_A_ESPECIFICACAO.md) é disciplina transversal de desenvolvimento: pode apoiar qualquer camada quando há software a especificar e validar. [Commands, Skills e Subsets](../governanca/COMMANDS.md) e [rastreabilidade](../operacao/RASTREABILIDADE.md) também atravessam camadas.

## Auditoria de um projeto

Comece pela revisão técnica, versão ativa e fontes operacionais pertinentes. Inventarie sem reorganizar. Para cada camada, classifique **APLICADA**, **PARCIAL**, **AUSENTE**, **NÃO JUSTIFICADA AGORA** ou **EXCESSIVA** e registre:

| Campo | Pergunta |
| --- | --- |
| Evidência | Que arquivo, configuração, teste ou execução sustenta a classificação? |
| Funcionamento | O que está confirmado, em qual revisão e ambiente? |
| Lacuna e impacto | Qual falha real a ausência ou excesso produz? |
| Próxima ação mínima | Qual mudança resolve o problema com menos custo? |
| Validação e rollback | Como provar melhora e recuperar o estado anterior? |

Um documento não prova implementação, uma Tool instalada não prova governança e vários Agents não provam coordenação correta. Procure equivalentes funcionais, não apenas nomes. Se uma camada anterior tem deficiência crítica, não use uma camada avançada para escondê-la. Não crie Loop sem parada, Graph para disfarçar fronteiras ruins nem índice para manter fontes concorrentes.

## Decidir a progressão

Escolha a próxima melhoria por problema verificável, benefício, maturidade das dependências, custo de manutenção, risco, forma de validação e possibilidade de rollback. **A próxima camada útil não é necessariamente o próximo número.** Se nenhuma mudança trouxer ganho real, registre que o projeto já tem maturidade suficiente para seu problema atual. A [matriz de auditoria](../templates/AUDITORIA_CAMADAS.md) é opcional.
