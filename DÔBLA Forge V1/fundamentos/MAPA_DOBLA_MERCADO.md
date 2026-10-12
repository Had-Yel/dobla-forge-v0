# Mapa DÔBLA ↔ termos de mercado

**Fonte normativa:** [documento oficial](../DOBLA_FORGE_V1_DOCUMENTO_OFICIAL.md). Este mapa facilita comunicação; equivalência é aproximada quando o alcance dos termos difere. Conceitos DÔBLA não são renomeados apenas porque existe vocabulário de mercado semelhante.

| DÔBLA | Termo relacionado | Distinção importante |
| --- | --- | --- |
| Cell | componente, módulo, serviço com boundary | Cell preserva responsabilidade e contrato arquitetural, não é qualquer ferramenta. |
| Agent como Cell | AI Agent | No DÔBLA, todo Agent tem fronteira de Cell; a definição operacional usa LLM, Harness, Loop e Tools. |
| Empower | bounded autonomy, authority envelope | É concessão explícita de autoridade adicional, não hierarquia. |
| Command | comando de invocação | Pode chamar Skill, Subset, Workflow ou ação; não é a capacidade. |
| Skill | reusable capability, agent skill | Procedimento reutilizável com propósito e limites. |
| Subset | prompt fragment, reusable prompt | Preserva o nome DÔBLA para orientação reutilizável; não vira Skill por padrão. |
| Hook | lifecycle/event hook | Gatilho com evento, efeito e permissão definidos. |
| Sensor | checker, validator | Produz sinal verificável após ação; não decide sozinho a política. |
| Conductor | Orchestrator, quando equivalente | A função precisa ser comparada antes de traduzir o nome. |
| Empower + Permissions | agent governance + access control | Autoridade concedida e acesso técnico são relacionados, mas distintos. |
| Log | activity/execution log | Histórico de acontecimentos, não estado corrente. |
| Evidência | validation evidence | Sustenta uma afirmação com contexto e limites. |
| Checkpoint | semantic recoverable state | Descreve onde o trabalho parou; commit pode sustentá-lo. |
| Snapshot | point-in-time capture | Captura pontual, sem semântica obrigatória de checkpoint. |
| Backup | recovery copy | Cópia orientada à recuperação. |
| Source of Truth | single source of truth | Uma autoridade vigente por informação/domínio. |
| Cache | derived temporary data | Não é fonte canônica nem evidência atual por si só. |
| Learning | cumulative validated learning | Pode ser local; promoção ao Forge é decisão separada. |
| Camadas de Aplicação | maturity/application model | Roteiro DÔBLA de sete camadas; não exige todas no projeto. |
| SDD | spec-driven development | Disciplina transversal; ferramentas são opcionais. |

Para limites operacionais, consulte [Agents](../arquitetura/AGENTS.md), [Commands](../governanca/COMMANDS.md), [rastreabilidade](../operacao/RASTREABILIDADE.md) e [Camadas de Aplicação](../evolucao/CAMADAS_DE_APLICACAO.md).
