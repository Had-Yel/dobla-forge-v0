# Log do DÔBLA Forge V0

Histórico da evolução do Forge. O estado e as regras vigentes estão no [documento oficial](../DOBLA_FORGE_V0_DOCUMENTO_OFICIAL.md); este log não os substitui.

## 2026-09-25 — Fundação inicial

- Lidos integralmente o documento oficial, o prompt de bootstrap, o material anterior e os dois Canvas existentes.
- Inspecionados em modo somente leitura exemplos de projetos DCC, ISESMT e Canastra, com foco em documentos principais, logs, agentes e integrações. A síntese e os limites dessa amostra estão em [decisões da V0](DOBLA_FORGE_V0_DECISOES.md).
- Criados o ponto de entrada, este log, o registro de decisões e três templates mínimos.
- Preservados os arquivos preexistentes sem alterações e sem refatorar projetos de referência.
- Preparado versionamento Git local do Forge, sem remote e sem publicação.
- Verificados links locais dos arquivos novos, os dois Canvas (JSON, IDs e conexões), ausência de padrões de chave privada/token nos arquivos da pasta e o conjunto de arquivos preparados no Git. Naquele momento, o primeiro commit permaneceu pendente porque não havia identidade Git configurada.

## 2026-09-25 — Primeiro checkpoint técnico

- O operador forneceu a identidade Git para este repositório; ela foi configurada localmente, sem alterar a configuração global.
- Os arquivos da V0 foram preparados para o commit inicial. Não foi criado remote nem feita publicação externa.

## 2026-09-25 — Organização da pasta

- A pedido do operador, os documentos e templates produzidos na primeira execução foram reunidos em `forge-v0/`. Os cinco artefatos preexistentes permaneceram na raiz.
- O `.gitignore` permanece na raiz por ser configuração de proteção do repositório inteiro. Links internos foram ajustados para a nova localização.

## 2026-09-25 — Estrutura do framework solicitada pelo operador

- Os cinco arquivos de origem foram movidos, sem edição de conteúdo, para `Início do Projeto/` na raiz do repositório.
- A pasta operacional anterior foi reorganizada como `DÔBLA Forge V0/`. O documento oficial foi copiado integralmente para ela como fonte normativa de trabalho; o original preservado documenta a origem.
- Criados guias para fundamentos, arquitetura, governança, operação e evolução. A organização documental descrita no guia de projetos se aplica a projetos que usam o DÔBLA, não à estrutura interna do Forge.
- Router e orquestração foram descritos como conceitos adiados, conforme a fonte oficial. O operador pediu revisão local antes de qualquer nova atualização no Git ou publicação no GitHub; esta reorganização permanece sem novo commit.

## 2026-09-25 — Referências de arquitetura e economia de contexto

- Lidas referências complementares da raiz do Obsidian Vault e de `Prompts/`, incluindo engenharia de sistemas de Agents, prompt mestre, estratégia de créditos, padrão SDR, padrão de backend/Supabase e materiais de contexto do DCC. A [matriz de origem](REFERENCIAS_COMPLEMENTARES.md) registra o aproveitamento e seus limites.
- O operador confirmou como prática geral o ciclo de conferir GitHub, ler e atualizar o arquivo master e consultar logs, testes e cache. A seção 27.1 do documento oficial incorpora essa regra nos projetos com fluxo de GitHub, sem presumir cache já implementado.
- Criados guias de ciclo de tarefa, engenharia de Agents, backend e integrações, aplicação SDR e templates opcionais de tarefa e registro de testes. Arquivos de referência e projetos existentes permaneceram intocados.

## 2026-09-25 — Lacunas históricas e Learning local

- Feita leitura de inventário, documentos, logs, relatórios, fluxos, código e planilhas legíveis dos clientes ISESMT e DCC, sem alterar esses projetos. Pastas de segredos, mídia e executáveis não foram usados para extrair princípios.
- O [registro de aprendizados](APRENDIZADOS_DOS_PROJETOS_DE_ORIGEM.md) distingue os projetos de cada cliente e documenta os limites da evidência. Canastra foi excluído como base de regras gerais por ser um chatbot simples de plataforma única.
- O [documento oficial](../DOBLA_FORGE_V0_DOCUMENTO_OFICIAL.md) passou a tratar Learning como aprendizado de cada projeto. Uma regra local validada pode prevalecer naquele projeto por Adaptation; o Forge não muda automaticamente. Uma eventual V1 dependerá de decisão futura do operador baseada no uso da V0.
- Complementadas as orientações sobre níveis de evidência, diferença entre código e versão ativa, identidade entre sistemas, evento causal versus estado consolidado e invalidação de cache. A coexistência de n8n e Supabase no ISESMT foi tratada como exemplo de implementação, não como prescrição tecnológica.
- Registro de decisão: [D-05](DOBLA_FORGE_V0_DECISOES.md). Verificações de links, alterações e conteúdo sensível devem acompanhar o checkpoint desta revisão.

## Para próximas entradas

Registre data, escopo, ação, resultado, verificação e referência ao artefato ou checkpoint quando houver. Uma mudança de regra deve apontar também para a alteração no documento oficial.
