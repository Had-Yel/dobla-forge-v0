# DÔBLA Forge V0

Framework adaptativo para orientar projetos com software, integrações, automações e Agents. **Tanto gente quanto agente.**

## Qual documento manda

[DOBLA_FORGE_V0_DOCUMENTO_OFICIAL.md](DOBLA_FORGE_V0_DOCUMENTO_OFICIAL.md) é a fonte normativa desta versão do framework. Os guias abaixo explicam como ler e aplicar seus conceitos; não criam regras concorrentes. Se houver divergência, prevalece o documento oficial. Alterar uma regra do Forge exige atualizar esse documento e registrar a mudança no [log](registro/DOBLA_FORGE_V0_LOG.md).

Os cinco arquivos anteriores à construção do framework foram preservados em [Início do Projeto](../Início%20do%20Projeto/). A cópia do documento oficial **nesta pasta** é a versão de trabalho do Forge V0; o arquivo em Início do Projeto permanece como referência de origem. Não edite as duas cópias independentemente.

## Mapa do framework

| Ramo | O que responde |
| --- | --- |
| [Fundamentos](fundamentos/PRINCIPIOS.md) | Quais princípios orientam decisões e limitam complexidade? |
| [Visão geral](arquitetura/VISAO_GERAL.md), [Cells](arquitetura/CELLS.md), [Agents](arquitetura/AGENTS.md) e [contratos](arquitetura/CONTRATOS.md) | Quais capacidades existem, onde terminam e como interagem? |
| [Estado e Source of Truth](arquitetura/ESTADO_E_SOURCE_OF_TRUTH.md) | Quem é autoridade para cada dado importante? |
| [Organização de projetos](arquitetura/ORGANIZACAO_DE_PROJETOS.md) | Como documentar e estruturar **um projeto que usa o DÔBLA**? |
| [Empower](governanca/EMPOWER.md), [Commands](governanca/COMMANDS.md) e [Adaptation/Conformance](governanca/ADAPTATION_E_CONFORMANCE.md) | Quem pode fazer o quê e como verificar adaptações? |
| [Security](operacao/SECURITY.md), [rastreabilidade](operacao/RASTREABILIDADE.md) e [observabilidade](operacao/OBSERVABILIDADE.md) | Como limitar risco, recuperar estado e entender o que aconteceu? |
| [Ciclo de tarefa e contexto](praticas/CICLO_DE_TAREFA_E_CONTEXTO.md), [engenharia de Agents](praticas/ENGENHARIA_DE_AGENTS.md) e [backend e integrações](praticas/BACKEND_E_INTEGRACOES.md) | Como aplicar o Forge com continuidade, economia de contexto e validação? |
| [Aplicação SDR](aplicacoes/AGENTE_SDR.md) | Como os conceitos se traduzem em um caso concreto sem virar regra geral? |
| [Learning](evolucao/LEARNING.md) | Como cada projeto aprende e adota regras próprias sem alterar o Forge? |
| [Router e orquestração](evolucao/ROUTER_E_ORQUESTRACAO.md) | Quais mecanismos permanecem opcionais e adiados na V0? |

## Aplicar em um projeto

1. Leia o [documento oficial](DOBLA_FORGE_V0_DOCUMENTO_OFICIAL.md) para entender as invariantes da V0.
2. Siga o [ciclo de tarefa](praticas/CICLO_DE_TAREFA_E_CONTEXTO.md): confira a revisão no GitHub quando o projeto o utilizar, leia o arquivo master e recupere logs e testes pertinentes. Identifique objetivo, estado corrente, responsáveis, dados importantes e Source of Truth por domínio. Use [organização de projetos](arquitetura/ORGANIZACAO_DE_PROJETOS.md) como referência, inclusive para projetos legados.
3. Defina Cells somente onde houver responsabilidade e fronteira reais; registre contratos nas interações entre elas. Se houver Agent, defina seus limites e qualquer Empower explícito.
4. Escolha a menor solução correta para o caso. Verifique o resultado, atualize o arquivo master, registre mudanças relevantes no log e evidências no registro de testes. Mantenha secrets fora da documentação comum e do Git.

Os [templates](templates/) são pontos de partida opcionais. O projeto pode usar seus documentos atuais se cumprirem a mesma função. As [referências complementares](registro/REFERENCIAS_COMPLEMENTARES.md) mostram como os materiais do Obsidian Vault foram adaptados.

Os [aprendizados dos projetos de origem](registro/APRENDIZADOS_DOS_PROJETOS_DE_ORIGEM.md) explicam as lacunas preenchidas nesta V0. Essa leitura foi feita para construir o framework; um novo projeto consulta seu próprio contexto e não precisa percorrer o acervo histórico.

## Estado da V0

O modelo de Cells, contratos, Empower conceitual, segurança, rastreabilidade, Source of Truth, Adaptation, Conformance e Learning local pertencem à base da V0. Router, Orchestrator, Task engine, Lease e alteração automática do Forge estão **adiados**. Uma eventual V1 será decidida depois com base nos registros de projetos que utilizarem a V0. Veja os [registros de construção](registro/) para histórico e decisões provisórias; eles não substituem a fonte normativa.
