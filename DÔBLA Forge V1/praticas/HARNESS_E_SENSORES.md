# Harness Engineering e Sensors

**Fonte normativa:** [documento oficial](../DOBLA_FORGE_V1_DOCUMENTO_OFICIAL.md), seções 11, 14, 16, 26 e 39. O Harness é o ambiente operacional em torno do modelo; sua forma concreta depende do projeto.

## Antes da ação

Guias, specs, contratos, fonte de contexto, critérios de aceite e arquivos de orientação ajudam o Agent a escolher a ação correta. A orientação deve apontar para a fonte canônica. Declare Tools, integrações, permissions de leitura/escrita, dados protegidos, custos, erros e efeitos externos. Não use prompt como substituto de autorização ou controle determinístico.

## Durante a ação

O Harness fornece acesso delimitado a Tools, estado da tarefa, memória quando necessária, chamadas a modelos, controle de falhas, observabilidade e handoff. [Empower](../governanca/EMPOWER.md) determina autonomia concedida; permissions determinam acesso executável. Uma Tool disponível não significa Tool autorizada. Hooks podem reagir a início, resultado, chamada de Tool, falha ou limite, com efeito e autoridade definidos.

## Depois da ação

**Sensor** produz sinal verificável: teste, lint, compilação, checagem de tipo, validação de esquema ou contrato, smoke test, health check ou outra medição. O sinal informa o Loop ou humano, que decide continuar, corrigir, escalar ou parar. Registre evidência e limite do Sensor; teste aprovado não prova automaticamente efeito no usuário final.

## Guardrails proporcionais

Para ciclos autônomos, defina teto de custo e tokens, máximo de tentativas, detecção de repetição sem progresso, stop condition e fallback humano. Aumente isolamento e supervisão conforme risco de dados, mutações e efeitos externos. A [segurança](../operacao/SECURITY.md) rege menor privilégio e proteção de secrets; [Loops e Graphs](../evolucao/LOOPS_E_GRAFOS.md) tratam iteração e composição. Não instale uma pilha universal de Harness em projeto pequeno.
