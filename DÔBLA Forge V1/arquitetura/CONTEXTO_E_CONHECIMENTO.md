# Arquitetura de Contexto e conhecimento

**Fonte normativa:** [documento oficial](../DOBLA_FORGE_V1_DOCUMENTO_OFICIAL.md), seções 13, 24, 27 e 39. Faz parte da Arquitetura de Execução; [organização de projetos](ORGANIZACAO_DE_PROJETOS.md) mostra uma aplicação possível.

## Localizar antes de carregar

O objetivo é permitir que humanos e Agents encontrem o contexto correto, carreguem apenas o necessário e preservem continuidade. Um caminho leve é **orientação global → projeto → orientação local → domínio ou objeto → fonte canônica**. `AGENT.md`, `AGENTS.md` ou equivalente é mapa de navegação e limites, não cópia de todo o projeto nem segunda Source of Truth. Índices adicionais surgem só quando reduzem busca real.

Uma informação vigente tem uma fonte canônica por domínio. Master contém o estado corrente do projeto; log conta como ele chegou lá; evidência sustenta afirmações; checkpoint sintetiza estado recuperável; cache é derivado e invalidável; índice aponta para fontes. Links cruzados podem relacionar projeto, cliente, pessoa, decisão e evidência sem duplicar seus conteúdos.

## Objeto certo e fronteira certa

Registre a informação no objeto a que pertence: estado de projeto no projeto; informação duradoura de cliente no cliente; fato sobre pessoa na fonte canônica dessa pessoa, quando sua reutilização justificar entidade própria. Projetos referenciam entidades externas quando necessário. Não imponha diretórios globais de pessoas ou clientes a todo projeto; a base de conhecimento DÔBLA e o ambiente do produto podem ser espaços distintos ligados por referência.

**Arquitetura da Solução** descreve o produto entregue, suas Cells, estado e contratos. **Arquitetura de Execução** descreve o ambiente de trabalho, contexto, fontes, logs, testes, versionamento e handoff. Um arquivo pode servir a ambos, mas sua autoridade deve ficar clara.

## Início, fim e recuperabilidade

Ao retomar, identifique revisão técnica, versão ativa e dado operacional autoritativo; sincronize a cópia de trabalho sem sobrescrever mudanças locais. Durante a tarefa, consulte diferenças, decisões e testes pertinentes. Ao encerrar, valide, atualize a fonte corrente, registre histórico e evidência, crie checkpoint quando necessário e publique o estado compartilhado conforme autorização. Antes de alteração disruptiva, preserve um estado recuperável. O [ciclo de tarefa](../praticas/CICLO_DE_TAREFA_E_CONTEXTO.md) detalha esse procedimento.

Use nomes legíveis, caminhos previsíveis, metadados mínimos e IDs estáveis apenas quando a identidade técnica for necessária. Divida arquivos por responsabilidade e necessidade de leitura, não por um limite universal de linhas. O [template de orientação](../templates/AGENT_ORIENTACAO.md) ajuda a mapear fontes sem replicá-las.
