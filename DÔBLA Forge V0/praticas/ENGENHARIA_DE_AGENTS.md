# Engenharia de Agents

**Fonte normativa:** [documento oficial](../DOBLA_FORGE_V0_DOCUMENTO_OFICIAL.md), seções 10–16, 26–28. Todo Agent é uma Cell especial; este guia detalha como projetá-la e operá-la.

## Especificação da tarefa

Uma tarefa para Agent deve indicar resultado esperado, escopo, dados e fontes autorizados, invariantes, operações permitidas, critério de aceitação, forma de validação e condições de parada ou escalonamento. Um prompt pode apontar para fontes existentes em vez de reproduzi-las. Não use instrução vaga como substituto para contrato, permissão ou teste.

## Contexto persistente e contexto da tarefa

O arquivo master sustenta o estado corrente do projeto. Contratos, decisões, registros de testes e log ficam localizáveis por referências curtas. A tarefa recebe apenas o recorte necessário. Um índice de navegação ou arquivo de instruções para agentes pode ajudar quando reduz busca; não se torna nova fonte normativa nem substitui a verificação do estado real.

## Ambiente de controle

Ferramentas, permissões, verificações, logs e revisão humana formam o ambiente em que o Agent opera. Para ações com efeito externo ou alto risco, defina limites e evidência antes de executar. O Agent não transforma capacidade de acesso em autorização; [Empower](../governanca/EMPOWER.md) explicita autonomia adicional.

## Validação e melhoria

Avalie comportamento com casos representativos, erros e casos de borda conforme o risco. Guarde revisão do Agent, entrada relevante sem segredos, expectativa, resultado observado e decisão tomada. Separe fato confirmado de inferência e texto gerado. Use falhas recorrentes para ajustar contrato, contexto, prompt, controle determinístico ou processo, preservando rastro da mudança.

Nenhum formato único de prompt, suíte de avaliação ou sistema de memória é obrigatório para todos os projetos.
