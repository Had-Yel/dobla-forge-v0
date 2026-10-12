# DÔBLA Forge V1

Framework adaptativo para orientar projetos com software, integrações, automações e Agents. **Tanto gente quanto agente.**

## Qual documento manda

[DOBLA_FORGE_V1_DOCUMENTO_OFICIAL.md](DOBLA_FORGE_V1_DOCUMENTO_OFICIAL.md) é a fonte normativa desta versão do framework. Os guias abaixo explicam como ler e aplicar seus conceitos; não criam regras concorrentes. Se houver divergência, prevalece o documento oficial. O [modelo de log](templates/PROJETO_LOG.md) se destina a cada projeto que usar o DÔBLA. O [log de atividades da construção deste framework](../Início%20do%20Projeto/LOG_DE_ATIVIDADES.md) fica fora da V1.

## Mapa do framework

| Ramo | O que responde |
| --- | --- |
| [Fundamentos](fundamentos/PRINCIPIOS.md) e [mapa DÔBLA ↔ mercado](fundamentos/MAPA_DOBLA_MERCADO.md) | Quais princípios orientam decisões e como os nomes se relacionam com termos de mercado? |
| [Visão geral](arquitetura/VISAO_GERAL.md), [Cells](arquitetura/CELLS.md), [Agents](arquitetura/AGENTS.md) e [contratos](arquitetura/CONTRATOS.md) | Como estruturar a solução e suas fronteiras? |
| [Contexto e conhecimento](arquitetura/CONTEXTO_E_CONHECIMENTO.md), [Source of Truth](arquitetura/ESTADO_E_SOURCE_OF_TRUTH.md) e [organização de projetos](arquitetura/ORGANIZACAO_DE_PROJETOS.md) | Como localizar informação vigente e organizar a execução sem duplicar fontes? |
| [Empower](governanca/EMPOWER.md), [Commands, Skills e Subsets](governanca/COMMANDS.md) e [Adaptation/Conformance](governanca/ADAPTATION_E_CONFORMANCE.md) | Quem pode fazer o quê e como verificar adaptações? |
| [Security](operacao/SECURITY.md), [rastreabilidade](operacao/RASTREABILIDADE.md) e [observabilidade](operacao/OBSERVABILIDADE.md) | Como limitar risco, recuperar estado e comprovar efeitos? |
| [Ciclo de tarefa](praticas/CICLO_DE_TAREFA_E_CONTEXTO.md), [Agents](praticas/ENGENHARIA_DE_AGENTS.md), [Harness e Sensors](praticas/HARNESS_E_SENSORES.md), [SDD](praticas/DESENVOLVIMENTO_ORIENTADO_A_ESPECIFICACAO.md) e [integrações](praticas/BACKEND_E_INTEGRACOES.md) | Como executar, validar e aprender com custo proporcional? |
| [Aplicação SDR](aplicacoes/AGENTE_SDR.md) | Como os conceitos se traduzem em um caso concreto sem virar regra geral? |
| [Learning](evolucao/LEARNING.md) | Como cada projeto aprende e adota regras próprias sem alterar o Forge? |
| [Camadas de Aplicação](evolucao/CAMADAS_DE_APLICACAO.md), [orquestração Multi-Agent](evolucao/ROUTER_E_ORQUESTRACAO.md) e [Loops e Graphs](evolucao/LOOPS_E_GRAFOS.md) | Como auditar maturidade e progredir até a menor arquitetura útil? |

## Aplicar em um projeto

1. Leia o [documento oficial](DOBLA_FORGE_V1_DOCUMENTO_OFICIAL.md) para entender as invariantes da V1.
2. Siga o [ciclo de tarefa](praticas/CICLO_DE_TAREFA_E_CONTEXTO.md): confira a revisão no GitHub quando o projeto o utilizar, leia o arquivo master e recupere logs e testes pertinentes. Identifique objetivo, estado corrente, responsáveis, dados importantes e Source of Truth por domínio. Use [organização de projetos](arquitetura/ORGANIZACAO_DE_PROJETOS.md) como referência, inclusive para projetos legados.
3. Use as [Camadas de Aplicação](evolucao/CAMADAS_DE_APLICACAO.md) para diagnosticar o que existe e escolher a próxima melhoria justificada. Defina Cells onde houver responsabilidade e fronteira reais; se houver Agent, registre limites, Harness, Sensors e Empower aplicável.
4. Para mudanças de software, aplique [SDD](praticas/DESENVOLVIMENTO_ORIENTADO_A_ESPECIFICACAO.md) no detalhe proporcional ao risco. Verifique o resultado, atualize o arquivo master, registre mudanças no log e evidências nos testes. Mantenha secrets fora da documentação comum e do Git.

Os [templates](templates/) são pontos de partida opcionais. O projeto pode usar seus documentos atuais se cumprirem a mesma função.

## Estado da V1

Cells, contratos, Empower, segurança, Source of Truth, rastreabilidade, Learning local e as sete Camadas de Aplicação pertencem à base conceitual da V1. O Forge orienta equipes Multi-Agent, Harness, SDD, Loops e Graphs; cada projeto implementa apenas o que sua necessidade e evidência justificarem. Router, Orchestrator, Task engine, Lease e alteração automática do Forge não são infraestrutura universal obrigatória. A V0 foi preservada em pasta separada; registros de construção e fontes da V1 ficam em [Início do Projeto](../Início%20do%20Projeto/).
