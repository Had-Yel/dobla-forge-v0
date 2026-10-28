# Ciclo de tarefa e economia de contexto

**Fonte normativa:** [documento oficial](../DOBLA_FORGE_V1_DOCUMENTO_OFICIAL.md), seções 13, 19, 24 e 27.1. Este guia aplica o ciclo sem exigir uma ferramenta ou árvore de arquivos única.

## 1. Conferir o estado técnico

Em projeto com GitHub, consulte a revisão remota, o ramo e as mudanças locais antes de começar. Compare com o que o arquivo master descreve. Se houver divergência, determine qual estado será trabalhado e registre a decisão; não substitua alterações locais silenciosamente. Em outro fluxo, consulte sua fonte técnica equivalente.

Confira separadamente a versão **ativa** no ambiente relevante. Código versionado, versão publicada e execução real podem divergir durante uma mudança; o Git não comprova sozinho o que está operando.

## 2. Montar o contexto mínimo

Leia o arquivo master para objetivo, arquitetura, estado corrente, decisões vigentes, riscos e próximos passos. Abra código, contratos, documentação, dados operacionais e histórico apenas no recorte exigido pela tarefa. Identifique a autoridade de cada informação: a revisão técnica, o dado operacional e a memória documental podem estar em lugares distintos.

Use arquivo de orientação ou índice como caminho para a fonte, não como substituto dela. Siga orientação global → projeto → domínio/objeto → Source of Truth quando essa navegação reduzir busca. A [Arquitetura de Contexto](../arquitetura/CONTEXTO_E_CONHECIMENTO.md) separa estado ativo, histórico, cache e índice.

Antes de repetir uma análise ou teste, procure no log e no registro de testes a execução anterior, sua revisão, ambiente, entrada, resultado e limitações. Compare o que mudou desde então. Reuse a evidência somente se ainda sustentar a decisão atual.

Antes de criar ou executar, verifique também componentes, integrações e endpoints existentes, além de pendências e checkpoints pertinentes. Reaproveite o que estiver adequado e autorizado. Um checkpoint indica o último estado conhecido; ele não reativa uma Task suspensa ou cancelada por si só.

## 3. Definir e executar

Declare objetivo, escopo, invariantes, autorização, critério de aceitação e validação proporcional ao risco. Para Agents, especifique fronteiras, ferramentas e Empower aplicável. Faça a menor alteração correta, observe o resultado real e execute testes dirigidos ao comportamento alterado e às regressões plausíveis.

## 4. Persistir o aprendizado

Atualize o arquivo master com o estado **vigente**, sem copiar todo o histórico. Registre a execução no log com resultado, referência à revisão e evidência. Acrescente o resultado ao registro de testes quando houver teste. A próxima tarefa deve conseguir distinguir o que está confirmado, o que é hipótese e o que falta validar.

## Cache sem obrigação de infraestrutura

Cache é uma opção quando repetir consulta ou cálculo tem custo relevante. Um cache útil identifica chave/escopo, fonte, revisão ou momento de origem, prazo/condição de validade e gatilho de invalidação. Pode começar como referência documental a uma evidência reutilizável; só implemente arquivo ou serviço próprio se houver benefício real. Cache vencido não prova estado atual.

Quando a informação vem de uma fonte mutável, considere mudanças nessa fonte ou na regra de derivação como gatilhos de invalidação, mesmo antes de vencer um prazo. Se a decisão depende do valor atual, releia a fonte de autoridade.

## Decisões econômicas

- Carregue o menor conjunto de fontes que permite decidir com segurança.
- Consulte diferenças entre revisões e resultados anteriores antes de fazer varreduras completas.
- Agrupe verificações relacionadas quando isso aumenta cobertura sem esconder falhas.
- Escolha recurso ou modelo conforme complexidade, risco e custo; valores e nomes comerciais mudam e pertencem à configuração atual do projeto.
- Use procedimento determinístico para regra determinística quando ele resolver o problema.

Economia não reduz validação necessária nem substitui verificação de fatos por resposta gerada.
