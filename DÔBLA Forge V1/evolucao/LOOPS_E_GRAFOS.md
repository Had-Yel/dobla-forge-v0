# Loop Engineering e Graph Engineering

**Fonte normativa:** [documento oficial](../DOBLA_FORGE_V1_DOCUMENTO_OFICIAL.md), seção 39. São disciplinas complementares, não etapas obrigatórias de todo projeto.

## Loop

Um Loop executa, observa o resultado e decide se continua até condição de parada. Pode ser orientado a tempo, objetivo, correção ou convergência. Defina objetivo verificável, estado entre iterações, Sensor de progresso, limite de tentativas e custo, detecção de repetição sem avanço, parada e fallback humano. Uma Skill pode ser chamada em um Loop; Skill não é o próprio mecanismo de repetição.

**Half-Loop** divide uma tarefa longa em etapas ou sessões, preservando estado e evidência suficientes para retomada com contexto renovado. Não dispense checkpoint apenas porque o histórico da conversa ainda existe.

## Graph

Um Graph descreve nós, arestas, condições, ramificações, paralelismo, junção e handoffs quando isso torna um fluxo complexo mais compreensível ou recuperável. Pode envolver um Agent, vários Agents, Tools ou Loops. Não é sinônimo de Multi-Agent nem depende de um fornecedor específico. Um fluxo linear curto continua linear.

Compare grafo definido antes da execução com rotas escolhidas dinamicamente. Mais liberdade pede limites, observabilidade e validação proporcionais. Quando houver recuperação por nó, registre estado, identidade da execução e regra para repetir ou compensar efeitos externos.

## Critério de adoção

Adote Loop se há necessidade real de repetição ou convergência. Adote Graph se caminhos, dependências ou paralelismo não cabem com clareza num fluxo simples. Avalie separadamente: um pode existir sem o outro. Para uso conjunto, explicite onde o Loop começa e termina no Graph e quem autoriza cada efeito. Consulte [Empower](../governanca/EMPOWER.md), [Harness e Sensors](../praticas/HARNESS_E_SENSORES.md) e [orquestração](ROUTER_E_ORQUESTRACAO.md).
