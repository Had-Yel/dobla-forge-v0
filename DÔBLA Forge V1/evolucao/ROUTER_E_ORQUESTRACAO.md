# Orquestração e arquitetura Multi-Agent

**Fonte normativa:** [documento oficial](../DOBLA_FORGE_V1_DOCUMENTO_OFICIAL.md), seções 11, 14, 29, 36 e 39. O [roteiro de camadas](CAMADAS_DE_APLICACAO.md) orienta quando aplicar esta capacidade.

## Direção e limite

O Forge V1 orienta equipes de Agents especializados e autonomia progressiva. Cada projeto adota apenas a coordenação que resolve seu problema. Vários Agents, por si só, não provam boa arquitetura; um Agent com Skills ou Subagents temporários pode ser suficiente. Cada Agent continua sendo uma Cell com responsabilidade, fronteira, contrato e autoridade explícita.

Pergunte **qual responsabilidade deixou de caber no mesmo Agent**. Uma divisão se justifica por especialidade, domínio, contexto, Tools, permissions, Empower, isolamento, paralelismo, handoff ou revisão independente. Evite executores redundantes que apenas multiplicam custo e comunicação.

## Padrões possíveis

| Padrão | Uso típico | Limite a verificar |
| --- | --- | --- |
| Triage / Router | Classificar e direcionar demanda | Critério de roteamento, falha e destino alternativo |
| Orchestrator–Worker / Manager–Specialists | Coordenar etapas e consolidar saídas | Autoridade, contratos e responsabilidade pelos efeitos |
| Handoff | Transferir responsabilidade | Estado, evidência e confirmação da transferência |
| Sequential / Pipeline | Passar resultado entre etapas | Contrato e tratamento de falha em cada fronteira |
| Parallel | Executar partes independentes | Isolamento, conflitos e regra de consolidação |
| Critic–Refiner | Avaliar e corrigir uma proposta | Critério objetivo, limite de tentativas e parada |
| Hierarchical, Group Chat ou Debate | Coordenar perspectivas múltiplas | Custo, convergência e autoridade final |

Conductor é nome histórico DÔBLA e pode corresponder a Orchestrator quando a função for equivalente. Nenhum padrão cria hierarquia de autoridade por si só. Router e Orchestrator não são componentes universais obrigatórios. Uma ferramenta como n8n pode coordenar um fluxo de projeto sem se tornar uma Cell superior.

## Workflows dinâmicos

O DÔBLA admite workflows dinâmicos como direção de autonomia: o Agent pode escolher passos dentro de um escopo concedido. Isso exige [Empower](../governanca/EMPOWER.md), permissions, budget, Tools autorizadas, condições de parada, [Sensors](../praticas/HARNESS_E_SENSORES.md), HITL e fallback. Passos determinísticos continuam válidos quando melhoram previsibilidade e segurança.

Task, Work Unit, Ownership, Lease e estado global podem ser implementados quando concorrência, recuperação ou rastreio de trabalho exigirem. Permanecem mecanismos opcionais, não estrutura padrão de todo projeto.
