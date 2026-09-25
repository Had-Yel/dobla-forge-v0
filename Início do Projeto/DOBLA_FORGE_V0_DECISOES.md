# Decisões e evidências da V0

Registro da primeira construção. Descreve escolhas e lacunas; não cria regras além do [documento oficial](../DÔBLA%20Forge%20V0/DOBLA_FORGE_V0_DOCUMENTO_OFICIAL.md).

## Evidência empírica usada

Leitura somente em projetos existentes no Vault:

- **DCC, IA SDR:** documento principal de controle e handoff, log cronológico separado, integrações com canal, Supabase, Calendly e DataCrazy, além de limites do Agent e separação de ambientes. A arquitetura e contratos aparecem no contexto do projeto, não numa árvore universal de Cells.
- **DCC, ANOTAQUI:** documento principal, log, auditorias e snapshots; esses artefatos têm funções distintas. Há muito histórico no documento principal, sinal para manter o template novo voltado ao estado corrente e deixar eventos datados no log.
- **ISESMT, Database e integração CRM:** documento principal e log separados; Database, n8n e CRM têm papéis diferentes, e o payload canônico explicita uma fronteira. Isso sustenta registrar contratos, mas não classificar toda infraestrutura como Cell.
- **ISESMT, WebChat Gerência SST:** um fluxo n8n coordena canal, Agent externo, CRM e persistência. Seu contrato de payload e estado são específicos desse projeto; não justificam Router universal no Forge.
- **Canastra, Chatbot:** base de conhecimento específica de fornecedor e artefatos Canvas/JSON, sem o mesmo conjunto documental dos outros casos. É evidência de que o template deve ser opcional e adaptável.
- **Git:** o Forge e as pastas documentais verificadas não tinham repositório. Há pelo menos um projeto web separado sob Git, mostrando uso localizado de versionamento, sem evidência de um único repositório para todo o Vault.

Esta é uma amostra, não um inventário exaustivo. Nenhum projeto de referência foi alterado.

Arquivos principais consultados, com caminhos relativos à raiz do Obsidian Vault:

- `FITMUCK/Clientes/DCC/P&R_DCC/Projetos_DCC/IA_SDR_DCC/PROJETO IA SDR DCC - CONTROLE E HANDOFF.md` e `FITMUCK/Clientes/DCC/P&R_DCC/Projetos_DCC/IA_SDR_DCC/Project_logs_DCC/IA_SDR_DCC/LOG_IA_SDR_DCC.md`.
- `FITMUCK/Clientes/DCC/P&R_DCC/Projetos_DCC/ANOTAQUI_DCC_APP/PROJETO DCC APP - CONTROLE E HANDOFF.md`.
- `FITMUCK/Clientes/ISESMT/P&R_ISESMT/Projetos_ISESMT/PROJETO DATABASE ISESMT.md`, `PROJETO DATABASE ISESMT - LOG DE ATIVIDADES.md` e `PROJETO INTEGRAÇÃO DATABASE-CRM ISESMT.md` nessa pasta.
- `FITMUCK/Clientes/ISESMT/P&R_ISESMT/Projetos_ISESMT/PROJETO WEBCHAT IA - GERENCIA SST.md` e seu log homônimo.
- `FITMUCK/Clientes/DANI CANASTRA/PROJETOS_CANASTRA/CHATBOT/DOCS DO PROJETO/BotConversa_Base_Conhecimento_Automacoes_2026-09-07.md`.

## Decisões provisórias

### D-01 — Manter a raiz física atual (superada)

- **Problema:** o prompt histórico chama a pasta de `Outros Projetos/DÔBLA`, mas os artefatos oficiais estão em `Outros Projetos/Pessoal/DÔBLA forge - Framework`.
- **Decisão:** manter a raiz com os cinco artefatos preexistentes e reunir os arquivos operacionais criados na subpasta `forge-v0/`, dentro da mesma pasta de projeto.
- **Justificativa e evidência:** evita cópia concorrente da fonte normativa e movimentação dos arquivos do usuário.
- **Impacto:** as duas origens ficam distinguíveis; links locais atravessam a fronteira entre raiz e subpasta. A nomenclatura física ainda difere do exemplo da doutrina.
- **Reversibilidade:** alta; uma mudança de pasta pode ser feita depois com revisão de links.
- **Status:** **SUPERADA** pela orientação posterior do operador de separar arquivos de origem e framework em duas pastas.
- **Revisão humana:** não pendente para a V0 atual.

### D-02 — Três templates, sem árvore obrigatória (revista)

- **Problema:** a V0 precisa ser utilizável sem transformar conceitos futuros em formulários vazios.
- **Decisão:** oferecer documento principal de projeto, log e registro de Cell/contrato. O último inclui seção condicional para Agent e Empower; Adaptation cabe no documento principal quando houver.
- **Justificativa e evidência:** principal + log repetem-se em DCC e ISESMT; contratos aparecem nas integrações; Agents já são usados. Não se observou demanda recorrente para template próprio de checkpoint, auditoria, Learning ou Router.
- **Impacto:** menos arquivos iniciais; o projeto escolhe o que aplicar.
- **Reversibilidade:** alta; templates podem ser editados ou acrescentados por uso comprovado.
- **Status:** **REVISTA**; a construção posterior acrescentou um template opcional de Empower, solicitado pelo detalhamento do ramo de governança.
- **Revisão humana:** experimentar os templates num projeto real e identificar campos desnecessários ou ausentes.

### D-03 — Git local do Forge

- **Problema:** a fonte técnica precisa ser versionável, mas esta pasta não tinha Git nem identidade de commit configurada.
- **Decisão:** inicializar repositório local e proteção básica de arquivos sensíveis, sem criar remote. Após o operador fornecer nome e e-mail, registrar o primeiro checkpoint técnico em commit.
- **Justificativa e evidência:** Git existe no ambiente e o documento oficial distingue estado técnico versionado de log e dados operacionais.
- **Impacto:** a V0 passa a ter um primeiro checkpoint técnico local.
- **Reversibilidade:** alta; não houve publicação externa.
- **Status:** **SUPERADA** quanto à ausência de remote: o operador aprovou posteriormente a publicação em repositório privado no GitHub, que passou a ser o remote do Forge.
- **Revisão humana:** reavaliar estratégia de backup e distribuição apenas se o uso exigir.

## Lacunas para uso real

- Nenhum projeto piloto foi adaptado ao Forge nesta execução; a utilidade dos templates ainda precisa ser observada no uso.
- Não há contrato técnico universal nem formato obrigatório de Empower, Adaptation ou Conformance. O documento oficial os define conceitualmente e cada projeto concretiza quando necessário.
- A publicação remota foi autorizada e realizada posteriormente; política de backup além do versionamento ainda não foi estabelecida.

## Direção posterior do operador

- Os cinco arquivos que deram origem ao trabalho ficam em `Início do Projeto/`, preservados sem edição.
- `DÔBLA Forge V0/` contém a fonte normativa de trabalho, guias por ramo e templates para aplicar o framework a projetos reais.
- O guia de organização descreve projetos **que usam** o DÔBLA; não impõe a árvore interna do Forge aos projetos.
- Router e estruturas correlatas permanecem conceituais e adiados na V0, conforme o documento oficial.
- A revisão local da reorganização foi concluída e o operador aprovou a publicação em repositório privado. Esta instrução histórica foi cumprida.

## D-04 — Continuidade de contexto e evidências

- **Problema:** referências de DCC, SDR e engenharia de Agents descrevem economia de contexto, mas a sequência de trabalho entre GitHub, arquivo master, testes e log precisava ficar explícita no Forge.
- **Decisão:** registrar o ciclo na seção 27.1 da fonte normativa e detalhá-lo no guia de práticas. Registrar testes em formato recuperável; usar cache apenas quando houver benefício e regra de invalidação.
- **Justificativa e evidência:** documentos complementares do Obsidian Vault e esclarecimento direto do operador. A [matriz de referências](REFERENCIAS_COMPLEMENTARES.md) distingue princípios gerais de detalhes específicos dos projetos.
- **Impacto:** a próxima tarefa pode reutilizar contexto e evidência sem presumir que um cache técnico já exista. O arquivo master continua a fonte de contexto corrente e o log continua histórico.
- **Reversibilidade:** alta nos guias e templates; alteração da regra oficial requer nova versão registrada.
- **Status:** **ADOTADA NA V0**.

## D-05 — Lacunas históricas e Learning por projeto

- **Problema:** os registros de ISESMT e DCC mostram diferenças entre artefato, publicação e efeito, além de regras locais aprendidas durante a execução. A V0 descrevia Learning como promoção de padrões recorrentes ao Forge, confundindo aprendizado do projeto com evolução do framework.
- **Decisão:** completar a V0 com Learning local, escala de evidência, comparação entre código versionado e versão ativa, reconciliação de identidade, evento causal versus estado consolidado e validade de cache. A regra melhor demonstrada por um projeto pode prevalecer nele mediante Adaptation registrada; não altera o Forge. Uma V1 poderá ser decidida depois com base em registros de projetos que usarem a V0.
- **Justificativa e evidência:** leitura histórica dos projetos de Database/CRM, WebChats, Backup e Dashboard do cliente ISESMT e de Anotaqui e IA SDR do cliente DCC, resumida em [aprendizados dos projetos de origem](APRENDIZADOS_DOS_PROJETOS_DE_ORIGEM.md). Canastra não foi usado como fundamento de regra geral.
- **Impacto:** a aplicação do Forge consulta o contexto do próprio projeto, sem exigir análise dos projetos de origem. Os guias detalham escolhas proporcionais sem impor n8n, Supabase, Router ou mecanismos universais.
- **Reversibilidade:** as regras desta V0 ficam versionadas; adaptações locais são rastreáveis no projeto.
- **Status:** **ADOTADA NA V0**, mediante orientação do operador. Nenhum projeto de origem foi modificado.
