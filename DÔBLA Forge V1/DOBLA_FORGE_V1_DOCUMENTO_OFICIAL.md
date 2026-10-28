# DÔBLA Forge V1
## Documento fundador, doutrina arquitetural e especificação conceitual

**Status:** V1 — Fundação inicial<br>
**Data de consolidação:** 2026-09-25<br>
**Natureza:** fonte normativa principal do DÔBLA Forge V1<br>
**Precedência:** quando materiais históricos, exemplos ou documentos anteriores divergirem deste documento, esta versão prevalece para a V1.

---

# 1. O que é o DÔBLA Forge

O **DÔBLA Forge** é um framework adaptativo para orientar a construção, evolução, operação e auditoria de projetos que combinam software, integrações, automações e agentes de inteligência artificial.

Ele não nasce para ser apenas mais um framework genérico de desenvolvimento. Seu foco está em cenários em que múltiplas ferramentas precisam ser integradas, Agents de IA participam do próprio sistema ou do processo de construção e manutenção, e mudanças de fornecedores, APIs, modelos ou ferramentas não deveriam exigir reconstruir o projeto inteiro.

O Forge fornece **princípios, critérios, fronteiras, protocolos e referências de decisão**. Ele não determina uma única implementação válida para todos os projetos.

> **O DÔBLA orienta. O projeto decide como concretizar.**

## 1.1 Identidade

O DÔBLA foi concebido para permitir colaboração entre humanos e Agents sem perder controle arquitetural, segurança, rastreabilidade ou capacidade de evolução.

> **Tanto gente quanto agente.**

---

# 2. O que o DÔBLA Forge não é

O Forge não deve ser interpretado como:

- uma arquitetura única obrigatória;
- uma árvore de diretórios universal;
- uma exigência de microserviços;
- uma exigência de Router, Orchestrator, filas, leases ou outros mecanismos;
- uma coleção de abstrações que todo projeto precisa implementar;
- um motivo para refatorar projetos existentes apenas para que “pareçam DÔBLA”;
- uma autorização para introduzir complexidade tecnicamente elegante sem necessidade real;
- um substituto para decisões específicas de negócio;
- um sistema que concede autonomia irrestrita a Agents.

Projetos anteriores ao Forge continuam válidos. O Forge deve conseguir **servir a eles**, ajudando a compreender, documentar e evoluir sua arquitetura, sem exigir retrofit artificial.

---

# 3. Fonte normativa e nuclearização

## 3.1 Fonte normativa

Na V1, este documento é a **fonte normativa principal** do DÔBLA Forge.

Outros arquivos podem existir para logs, templates, evidências, testes, exemplos, Canvas, referências e documentação operacional. Esses artefatos não devem criar regras concorrentes.

Quando uma regra do Forge precisar ser alterada, a mudança deve ser refletida na fonte normativa.

## 3.2 Nuclearização

O DÔBLA favorece uma **raiz previsível** para documentos e projetos. O objetivo não é impor nomes de pastas, mas reduzir dispersão, ambiguidade e busca desnecessária.

Uma referência compatível com o modelo de trabalho atual é:

```text
Obsidian Vault/
└── Organização/
    ├── Atividades/
    ├── Relatórios/
    ├── Clientes/
    │   └── Cliente/
    │       ├── Informações do negócio/
    │       └── Projetos/
    │           └── Projeto/
    │               ├── arquivo master do projeto
    │               ├── log
    │               ├── documentos
    │               └── artefatos necessários
    └── Outros Projetos/
        └── DÔBLA/
```

Essa árvore é **referência**, não obrigação.

Segredos e materiais de segurança sensíveis devem permanecer segregados do conteúdo comum e do versionamento normal.

---

# 4. Adaptabilidade

**Adaptabilidade é princípio-base do DÔBLA Forge.**

Cada projeto possui domínio, riscos, ferramentas, restrições, maturidade, equipe, orçamento e necessidades diferentes. Portanto, o Forge não deve transformar referências em obrigações universais.

> **O DÔBLA define princípios, fronteiras e critérios; a implementação concreta se adapta à realidade de cada projeto.**

Isso significa que:

- um projeto pode usar Supabase e outro não;
- um projeto pode precisar de Router e outro não;
- um projeto pode ter um Agent e outro vários;
- um projeto pode usar outra organização documental;
- um projeto pode manter Source of Truth em sistema externo;
- um projeto legado pode adotar somente princípios úteis no momento.

Adaptabilidade não significa ausência de rigor. Ela não pode destruir invariantes fundamentais como fronteiras claras, contratos explícitos quando componentes se comunicam, segurança proporcional ao risco, ausência de escalada implícita de autoridade, rastreabilidade das mutações relevantes, isolamento de responsabilidades, clareza de Source of Truth e minimização do blast radius.

---

# 5. Custo de mudança

Decisões devem receber rigor proporcional ao custo futuro de mudança.

> **Quanto maior o custo de mudança futura, maior deve ser o cuidado arquitetural presente.**

Decisões tipicamente caras incluem:

- forma de comunicação entre Cells;
- contratos;
- fronteiras de responsabilidade;
- identidade e autorização;
- segurança estrutural;
- persistência de estados importantes;
- dependências centrais.

Decisões tipicamente mais baratas incluem bibliotecas locais, utilitários substituíveis, detalhes visuais e implementações periféricas.

> **Rigidez onde a estabilidade é necessária; flexibilidade onde aprendizado e mudança ainda são esperados.**

---

# 6. Base Evolutiva

O DÔBLA prioriza o **macro e a fundação** antes dos micros.

> **Primeiro construir e proteger fundação, fronteiras, contratos e regras estruturais. Detalhes e casos específicos entram progressivamente quando necessidades reais surgirem.**

Consequências:

- não tentar prever todas as exceções;
- não construir hoje tudo que talvez seja necessário amanhã;
- preservar pontos de evolução sem implementar antecipadamente o futuro;
- refatorar a partir de evidência real;
- evitar transformar possibilidades em obrigações.

---

# 7. Complexidade Justificada, KISS e YAGNI

Nenhuma complexidade relevante deve existir sem uma necessidade, risco ou requisito identificável.

Antes de adicionar uma camada, abstração, Agent, fila, cache, fallback, plugin, workflow ou mecanismo de extensibilidade, perguntar:

1. Existe um problema concreto agora?
2. Qual é a menor solução correta?
3. O custo de adicionar depois seria realmente alto?
4. A complexidade reduz um risco real?
5. Estou respondendo a evidência ou a hipótese?
6. Posso apenas preservar um ponto de extensão?

Referências:

- **KISS:** preferir a solução mais simples que resolva corretamente;
- **YAGNI:** não implementar capacidade baseada apenas em hipótese futura;
- **design evolutivo:** permitir evolução sem tentar desenhar a versão final de antemão.

---

# 8. Responsabilidade, coesão, acoplamento e blast radius

Cada componente deve possuir responsabilidade arquitetural compreensível.

Pergunta central:

> **Qual é a responsabilidade principal deste componente e por qual motivo ele deve mudar?**

Uma arquitetura saudável tende a:

- manter elementos da mesma responsabilidade próximos;
- evitar que um componente conheça detalhes internos de outros;
- minimizar dependências desnecessárias;
- reduzir o número de componentes afetados por mudanças locais;
- evitar que tecnologia periférica defina o domínio.

**Alta coesão** concentra uma capacidade clara.

**Baixo acoplamento** depende apenas do necessário.

**Blast radius** é o raio de impacto de uma mudança ou falha. O DÔBLA busca mantê-lo pequeno.

---

# 9. Núcleo estável e periferia flexível

O DÔBLA distingue identidade arquitetural de implementação concreta.

## 9.1 Núcleo

Tende a conter:

- princípios;
- invariantes;
- contratos;
- identidade das responsabilidades;
- regras de segurança fundamentais;
- modelo conceitual de Cells;
- regras de autoridade e autonomia.

## 9.2 Periferia

Pode conter:

- Supabase;
- n8n;
- provedores de IA;
- bancos;
- storage;
- canais;
- SDKs;
- APIs;
- integrações;
- adaptadores;
- tecnologias específicas.

Teste conceitual:

> **Se esta tecnologia desaparecer amanhã, a identidade do projeto continua existindo?**

Se não, pode haver acoplamento excessivo entre núcleo e detalhe periférico.

---

# 10. DÔBLA Cells

## 10.1 Definição

Uma **Cell** é uma unidade arquitetural com:

- responsabilidade própria;
- fronteira identificável;
- serviços requeridos e/ou prestados;
- contratos explícitos nas interações externas;
- capacidade de evoluir internamente sem forçar mudanças desnecessárias no restante do sistema;
- possibilidade de substituição quando outra Cell puder cumprir a mesma função e os mesmos contratos.

> **Cell é um bloco arquitetural isolável, intercambiável e contratual, criado para cumprir uma responsabilidade específica dentro do sistema.**

## 10.2 Quando algo merece ser Cell

Algo tende a merecer o status de Cell quando:

- possui responsabilidade própria;
- oferece ou consome serviços identificáveis;
- tem fronteira clara;
- possui portas de comunicação;
- pode ser testado ou analisado de forma suficientemente isolada;
- consegue mudar internamente preservando o restante do sistema;
- pode, quando arquiteturalmente viável, ser substituído por outro bloco que cumpra o mesmo contrato.

Não existe necessidade de transformar todo módulo técnico em Cell.

## 10.3 Ferramentas externas

Uma ferramenta externa pode formar uma Cell quando é integrada como capacidade arquitetural independente.

A unidade concreta deve considerar o **acesso/instância efetiva**. Duas contas isoladas de uma mesma plataforma, com credenciais e fronteiras de acesso diferentes, podem representar Cells distintas.

## 10.4 Infraestrutura não vira Cell automaticamente

Banco de dados, tabela, Edge Function, função utilitária, SDK ou mecanismo de transporte **não se tornam Cells apenas por existirem**.

Eles podem permanecer como:

- infraestrutura;
- módulo técnico;
- adaptador;
- implementação interna.

Só devem ser elevados a Cell quando realmente adquirirem responsabilidade e fronteira arquitetural próprias.

## 10.5 Centro e periferia da Cell

O **centro** de uma Cell é sua função/responsabilidade.

A forma interna como essa função é executada é periférica em relação aos consumidores.

> **A função precisa permanecer. A implementação pode mudar.**

## 10.6 Intercambiabilidade

> **Uma Cell deve preservar a possibilidade de ser movida, substituída ou reimplementada sem reconstrução ampla do projeto, desde que sua responsabilidade e seus contratos sejam preservados.**

Isso não significa substituição sem trabalho técnico. Significa impedir que detalhes internos se espalhem de forma que tornem a troca estruturalmente proibitiva.

## 10.7 Portas e contratos

As **portas** são os pontos autorizados de interação.

Os **contratos** definem o que pode atravessar essas portas.

Uma Cell deve conhecer de outra Cell apenas o necessário para solicitar um serviço, receber resultado, tratar erros previstos e respeitar permissões aplicáveis.

A Cell A não deve conhecer a lógica interna da Cell B.

## 10.8 Incompatibilidade de contrato

Se uma Cell espera um formato e outra entrega outro, a incompatibilidade deve ser resolvida na fronteira.

A solução deve ser proporcional à necessidade. Pode ser ajuste da própria Cell, adaptador simples, transformação no ponto de integração ou mecanismo intermediário.

O DÔBLA não exige uma camada universal de tradução se o problema puder ser resolvido de forma mais simples.

## 10.9 Hierarquia plana

Por padrão, Cells possuem **hierarquia plana**.

Nenhuma Cell está automaticamente acima de outra.

Autoridade especial precisa ser explícita.

> **Capacidade técnica não implica autoridade arquitetural.**

## 10.10 Autonomia e autoridade

Uma Cell pode executar internamente sua responsabilidade. Isso não significa autoridade implícita para modificar outra Cell, mudar contratos alheios, ampliar o próprio acesso, alterar regras de governança ou modificar a si mesma autonomamente quando isso não foi autorizado.

Em Cells agentivas, autoridade adicional é governada por Empower.

## 10.11 Isolamento de falhas

A fronteira da Cell também atua como fronteira de contenção.

Uma falha interna não deve corromper o estado interno de outra Cell, alterar outra Cell de forma não contratual, vazar detalhes internos desnecessários ou contaminar estruturalmente o sistema.

Dependências podem sentir o efeito da indisponibilidade. Em uma cadeia serial, se uma Cell necessária falhar, a execução pode parar. Isso não viola isolamento; é dependência operacional.

O que não deve ocorrer é **propagação de dano interno**.

## 10.12 Composição e “mitose”

Na implementação inicial, uma Cell não deve ser artificialmente dividida em sub-Cells. A estrutura interna pertence à própria Cell.

Durante a evolução, pode surgir separação real. Se duas partes internas passam a possuir responsabilidades próprias, fronteiras distinguíveis, portas e contratos distintos, serviços próprios e possibilidade de substituição independente, a Cell original pode ser reconhecida como tendo se dividido em duas Cells.

Essa evolução é chamada informalmente de **mitose da Cell**.

> **Mitose é consequência de evolução observada, não objetivo de design inicial.**

---

# 11. DÔBLA Agents

> **No DÔBLA, todo Agent de IA é uma Cell especial.**

O Agent não é tratado como componente informal escondido no sistema.

Como Cell, possui responsabilidade, fronteira, portas, contratos, dependências, acessos, limites, observabilidade e regras de segurança.

É uma Cell especial porque pode interpretar contexto, tomar decisões, selecionar ações, chamar ferramentas, executar mutações, receber autonomia e produzir comportamento não totalmente determinístico.

Por isso, Agents estão sujeitos a protocolos adicionais do Forge, principalmente Empower, observabilidade, rastreabilidade, segurança, supervisão e limites de autoridade.

Na V1, **Agent = LLM + Harness + Loop + Tools** é uma definição operacional do DÔBLA, não uma fórmula universal do mercado. O LLM produz interpretações e decisões probabilísticas; o Harness organiza contexto, ferramentas, permissões, sensores, falhas e estado; o Loop permite agir, observar e decidir a próxima etapa; Tools executam capacidades delimitadas. Um Agent pode ser simples e ter apenas o ciclo necessário ao seu contrato.

Role define a responsabilidade operacional; Persona define estilo e não concede acesso. Subagent é um Agent temporário com contexto e escopo próprios, usado quando especialidade, isolamento, paralelismo ou redução de contexto trouxerem ganho real. Tool é capacidade executável; Plugin pode distribuí-la; MCP é protocolo de integração, não sinônimo de Tool. Memória persistente, contexto de sessão, estado da tarefa, cache e histórico têm funções diferentes.

---

# 12. Contratos

Contrato é a promessa mínima entre componentes.

Deve definir, conforme necessário:

- entrada;
- saída;
- semântica;
- formato;
- garantias;
- erros;
- permissões;
- limites;
- invariantes.

Um contrato não deve expor detalhes internos que não sejam necessários.

> **O interior pode mudar; a fronteira precisa permanecer previsível.**

Contratos podem ser representados por schemas, payloads, APIs, eventos, queries, interfaces, Commands ou outros protocolos. O DÔBLA não obriga um formato técnico único.

---

# 13. Estado, dados e Source of Truth

## 13.1 Estado

Estado é uma informação mutável relevante para o sistema, como reunião agendada, lead qualificado, atendimento aberto, configuração ativa ou versão vigente.

## 13.2 Dados internos

Dados usados apenas internamente por uma Cell podem permanecer privados à sua fronteira.

## 13.3 Dados compartilhados

Um dado pode ser consumido por várias Cells sem possuir propriedade compartilhada. Quando outra Cell precisa do dado, o acesso deve ocorrer pela forma autorizada pelo projeto.

## 13.4 Source of Truth operacional

> **Cada dado importante deve possuir uma fonte de verdade claramente identificável.**

A fonte da verdade é **definida por projeto e por domínio de dado**.

O DÔBLA não determina que ela esteja no backend, Supabase, CRM, Calendly ou outro lugar.

Exemplo: Calendly pode ser autoridade do horário de uma reunião, enquanto uma tabela interna mantém um espelho. O espelho não se torna automaticamente uma segunda autoridade.

## 13.5 Source of Truth técnica

A Source of Truth do estado técnico versionado é diferente da Source of Truth dos dados operacionais.

Na V1, **Git/GitHub** deve ser usado como referência do estado técnico versionado quando o projeto estiver sob esse fluxo.

## 13.6 Single Source of Truth e cópias derivadas

Cada informação vigente deve ter uma fonte canônica identificável. Índice, cache, snapshot, backup e log podem conter referências ou cópias derivadas, temporais ou históricas; não se tornam autoridades concorrentes. Se uma fonte mudar, atualize a fonte vigente e invalide ou reconcilie derivados conforme o contrato. Identidade humana legível é o default; IDs técnicos estáveis surgem quando integração, automação ou mudança de nome os exigirem.

---

# 14. DÔBLA Empower

**Empower** é o mecanismo conceitual de concessão explícita de autonomia e autoridade adicional a uma Cell agentiva.

> **Empower amplia autoridade dentro de um escopo; não cria superioridade hierárquica.**

O Envelope de Autonomia pode declarar capabilities, escopo, ferramentas, recursos, leitura/escrita, ações permitidas e proibidas, limite temporal, stop conditions, escalation conditions, observabilidade, validação e rollback.

O formato concreto pode variar por projeto.

Princípios:

- Agent não recebe autonomia extra apenas por ser IA;
- autonomia adicional é concessão;
- nenhum Agent pode expandir sozinho seu próprio Empower;
- autonomia não escala hierarquia implicitamente;
- o teto padrão é o contexto autorizado do projeto;
- autorização ambígua não é elevação.

Commands podem ser emitidos diretamente por humanos mesmo quando Empower autônomo está desativado, desde que a ação solicitada seja permitida.

---

# 15. DÔBLA Commands

Commands são mecanismos formais de invocação do Forge. Um Command pode acionar uma Skill, Workflow, ação governada ou Subset; ele não é a capacidade invocada.

Todo Command começa com `/`.

Gramática conceitual:

```text
/<command> <target> <parameters> <modifiers>
```

Características:

- parâmetros e modificadores são palavras simples;
- não usar `--flag` como convenção primária;
- nova linha encerra o Command;
- `::` separa Command de instrução natural na mesma linha.

Exemplo:

```text
/supervision agent auditor live quiet :: analise comportamento compatível com prompt injection
```

## 15.1 `force`

`force` é modificador reservado à ação humana.

> **Force força execução; não força autorização.**

`force` não pode alterar Empower, ampliar autoridade, ultrapassar hard limits de Security ou quebrar hierarquia.

A gramática está definida conceitualmente, mas a V1 não precisa implementar parser completo nem biblioteca extensa de Commands.

**Skill** é procedimento ou capacidade reutilizável com entrada, execução, limites e resultado reconhecíveis. **Subset** preserva a nomenclatura DÔBLA para um prompt ou fragmento de orientação reutilizável. Um Subset pode ser usado por uma Skill ou chamado por Command, mas não se transforma automaticamente em Skill. **Hook** é gatilho associado ao ciclo de vida, como início, chamada de Tool, resultado, falha ou limite; deve ter efeito e permissão claros. Nenhum desses elementos amplia autoridade por si só.

---

# 16. Security e DevSecOps

Segurança é pilar desde o início.

Ciclo conceitual:

```text
design
→ develop
→ test
→ observe
→ detect
→ contain
→ investigate
→ correct
→ validate
→ record
→ learn
```

Princípios:

- security by design;
- least privilege;
- menor exposição;
- segregação de secrets;
- blast radius reduzido;
- rastreabilidade;
- observabilidade;
- controles proporcionais ao risco;
- nenhuma autoridade implícita.

## 16.1 Secrets

Secrets incluem API keys, tokens, senhas, webhook secrets, certificados e credenciais.

Regras:

- não hardcode;
- não copiar para logs;
- não copiar para prompts comuns;
- não colocar em Git;
- não inserir no arquivo master do projeto;
- referenciar em vez de reproduzir sempre que possível.

## 16.2 Security Vault

Quando necessário, materiais sensíveis podem ficar em zona externa à árvore operacional comum:

```text
security-vault/
├── secrets/
├── supervision/
├── evidence/
├── incidents/
└── audit/
```

A estrutura é adaptável.

## 16.3 Separação do domínio supervisionado

> **O objeto supervisionado não deve controlar, autorizar nem possuir acesso ao mecanismo que o supervisiona.**

---

# 17. Security Commands

## 17.1 `/kill`

Interrupção emergencial de alvo autorizado.

**Kill para.**

Não implica apagar arquivos nem desfazer alterações.

## 17.2 `/restrict`

Contenção de capacidade, conexão, ferramenta, escrita ou outra superfície.

**Restrict contém.**

Restrição pode reduzir autoridade; nunca elevá-la implicitamente.

## 17.3 `/supervision`

Observação e reconstrução de atividade.

**Supervision explica.**

Pode consultar logs, evidências, ações, chamadas, alterações, telemetria e eventos autorizados.

Modificadores conceituais:

- `quiet`: baixo ruído e não intrusivo;
- `verbose`: maior detalhe operacional;
- `trace`: telemetria técnica máxima disponível;
- `surface`: expõe resultado no domínio operacional normal;
- `live`: supervisão contínua;
- `stop`: encerra supervisão live.

Por padrão, evidências sensíveis de supervisão permanecem no domínio protegido.

---

# 18. Rastreabilidade

> **Nenhuma mutação relevante sem rastro. Nenhum rastro sem referência.**

O objetivo é permitir auditoria, debug, continuidade, recuperação, handoff, evidência, aprendizagem, prestação de contas e análise de custo/esforço.

A implementação concreta do log pode variar por projeto.

---

# 19. Log, Checkpoint e Git

## 19.1 Log

Log responde:

> **O que aconteceu?**

É trilha histórica de alterações, execuções, decisões, erros, resultados, testes, atores, datas e referências.

O log não precisa representar estado recuperável.

## 19.2 Checkpoint

Checkpoint responde:

> **Em qual estado recuperável o projeto ficou?**

É um marco do estado do projeto em determinado momento.

Evidência é o registro verificável que sustenta uma afirmação: teste, resposta, medição, estado consultado ou efeito observado. Log relata acontecimentos; evidência comprova o que foi verificado; checkpoint sintetiza um estado recuperável. Snapshot captura um ponto no tempo e Backup preserva uma cópia para recuperação. Nenhum deles se torna automaticamente a fonte do dado vigente.

## 19.3 Git/GitHub

Com Git/GitHub incorporado ao fluxo, commits e tags podem exercer papel de checkpoints técnicos.

O Git/GitHub atua como Source of Truth do **estado técnico versionado**, não como autoridade automática de dados operacionais externos.

```text
Log        = histórico do que aconteceu.
Checkpoint = estado recuperável.
Git        = mecanismo de versionamento/checkpoint técnico.
```

---

# 20. Snapshot, Backup e Rollback

**Snapshot** é captura pontual de escopo específico.

**Backup** é cópia de recuperação de escopo mais amplo ou estado relevante/estável.

Não é necessário guardar indefinidamente todas as cópias intermediárias.

Categorias conceituais:

- snapshot operacional;
- checkpoint intencional;
- versão estável/backup relevante.

Pruning deve ser orientado por evidência, não por eliminação silenciosa.

Princípio de rollback:

> **Antes de desfazer, preservar.**

Fluxo padrão:

```text
preserve
→ rollback
→ validate
→ log
```

`no-preserve` pode existir quando o humano explicitamente decide descartar o estado atual. Mesmo nesse caso, o rollback deixa rastro.

---

# 21. DÔBLA Adaptation

**Adaptation** registra exceção ou adaptação intencional dos defaults do Forge em determinado contexto.

Pode ser aplicada por organização, cliente, projeto, branch, ambiente ou outro escopo justificável.

Quando relevante, registra regra adaptada, justificativa, escopo, autor, data e impacto.

Se o Learning do projeto demonstrar uma regra melhor que um default do Forge para aquele contexto, a regra local registrada prevalece naquele escopo. A decisão deve explicar como preserva ou trata as invariantes e não muda o documento oficial.

> **A adaptação contextualiza o padrão; não destrói o princípio-base.**

---

# 22. DÔBLA Conformance

**Conformance** verifica se o estado observado está coerente com princípios e regras aplicáveis.

Antes de alertar divergência, considera Adaptations válidas.

Conformance pode detectar, apontar, recomendar e explicar. Não deve automaticamente mover, renomear ou modificar elementos sem autoridade apropriada.

---

# 23. DÔBLA Learning

Learning é o ciclo pelo qual **cada projeto que usa o DÔBLA** melhora suas próprias regras e práticas a partir de histórico verificável. Consultar outros projetos não é condição para aprender nem requisito para iniciar uma tarefa.

```text
problema ou oportunidade no projeto
→ registro
→ análise de causa e alcance
→ proposta
→ validação proporcional ao risco
→ adoção no projeto
```

Uma prática pode se tornar princípio **dentro do próprio projeto** após uma ocorrência, sem esperar repetição em outros projetos, quando problema, causa, condições de aplicação, limites e validação estiverem claros. Se uma regra melhor substituir uma orientação default do Forge naquele projeto, registre a adaptação, seu alcance e a razão da escolha. Registre também o que foi observado, o que ainda é hipótese e as consequências da decisão. Atualize o arquivo master com a regra vigente, preserve o histórico no log e vincule a evidência de teste. Revisão humana e autorização seguem risco, Empower e regras do projeto; Learning não concede poderes novos.

**Evoluir o próprio Forge é outro ato.** Uma regra local não altera a fonte normativa. Os registros de projetos que utilizarem o Forge poderão embasar uma versão futura, mediante decisão deliberada do operador, conforme a seção 38. Projetos anteriores não precisam ser revisitados para que um projeto aprenda ou adote uma regra própria.

O aprendizado acumulativo permite reutilizar conhecimento validado em projetos seguintes quando o contexto for compatível. A passagem de uma prática local para o repertório geral do Forge depende de análise de portabilidade, evidência, limites e decisão explícita; recorrência pode reforçar a proposta, mas não impõe uma regra automaticamente.

Automação que altera o Forge por conta própria permanece fora da V1.

> **Contexto → ação → evidência → aprendizado → próximo contexto melhor.**

---

# 24. Organização documental de projetos

O DÔBLA não impõe árvore universal.

> **A localização deve ajudar humanos e Agents a inferir responsabilidade e contexto sem busca excessiva.**

Uma estrutura deve ser previsível, simples, consistente, adaptável e rasa o suficiente para não criar navegação desnecessária.

O modelo organização → cliente → projeto já utilizado é referência válida.

## 24.1 Arquivo master do projeto

Cada projeto deve possuir uma fonte principal de contexto corrente, aqui chamada conceitualmente de **arquivo master do projeto**.

Ela pode concentrar, conforme o projeto:

- objetivo;
- arquitetura atual;
- decisões vigentes;
- Cells;
- Agents;
- integrações;
- invariantes;
- riscos;
- estado corrente;
- pendências;
- próximos passos;
- referências para evidências e logs.

A V1 não exige separar Brief, Context e Ledger em arquivos distintos. Esses conceitos podem existir como seções ou referências quando úteis, mas não devem competir com a fonte principal do projeto.

## 24.2 Log separado

O log pode permanecer separado porque sua função é histórica, não representar estado corrente.

## 24.3 Journal

Um diário operacional humano pode existir em nível superior ao projeto. Ele não é automaticamente Source of Truth do projeto. Agents não recebem acesso amplo ao Journal por padrão.

Na Arquitetura de Execução, um arquivo de orientação como `AGENT.md` ou equivalente pode funcionar como **mapa**, apontando para projeto, domínio, contratos, estado e evidências. Não deve duplicar o arquivo master. Conhecimento reutilizável sobre pessoas, clientes ou ferramentas pode ter fonte própria fora do produto, vinculada ao projeto por referência. Crie índice ou metadado apenas quando reduzir busca ou ambiguidade reais.

---

# 25. Convenções de arquivos

O Forge favorece nomes previsíveis.

Default de referência:

- lowercase quando possível;
- ASCII em nomes técnicos quando reduzir incompatibilidade;
- evitar espaços quando necessário para tooling;
- `_` pode separar campos semânticos;
- `-` pode compor palavras dentro de um campo.

Exemplo:

```text
agente-sdr_dcc_supabase_super-function.sql
```

Isso é convenção default, não obrigação acima de requisitos do ecossistema.

---

# 26. Observabilidade

A arquitetura deve permitir responder:

- o que aconteceu;
- onde;
- quando;
- qual componente participou;
- qual resultado;
- qual erro;
- quais eventos estão correlacionados.

Pode utilizar logs, IDs de correlação, métricas, eventos, tracing e auditoria.

A implementação pode evoluir. A capacidade de observar não deve ser ignorada.

Para declarar um resultado, distinga desenho, teste local, versão registrada, publicação, versão ativa, aceitação por um provedor e efeito observado no destinatário ou no estado de autoridade. Uma etapa não prova automaticamente a seguinte. Registre a evidência alcançada e a pendência de verificação conforme o risco do fluxo.

---

# 27. Eficiência e economia de contexto

O DÔBLA considera custo de contexto, tokens, chamadas, tempo e computação.

Princípios:

- contexto mínimo suficiente;
- não carregar o projeto inteiro quando uma fração basta;
- usar convenção para reduzir busca;
- usar hashes/diffs quando apropriado;
- cache antes de recomputação quando houver benefício real;
- modelo adequado à tarefa;
- execução determinística antes de IA quando determinismo resolver;
- registrar métricas úteis quando o custo justificar.

Context Builder, Cache e Model Router são possibilidades de evolução, não requisitos universais da V1.

Context Engineering é disciplina de localizar, selecionar e carregar informação sob demanda, não de colocar mais texto na janela. A navegação de referência é orientação global → projeto → orientação local → domínio ou objeto → fonte canônica. Um índice aponta para a informação; não vira segunda fonte de verdade. Cache é derivado, descartável e condicionado à validade de sua origem.

## 27.1 Ciclo de contexto por tarefa

Ao iniciar uma tarefa em um projeto que usa GitHub, conferir a revisão remota e compará-la com o estado local antes de tomar o código local como vigente. Em projetos com outro fluxo de versionamento, consultar a fonte técnica equivalente. Divergências devem ser resolvidas ou explicitadas antes de mudanças dependentes delas; a consulta não autoriza sobrescrever trabalho local.

Ler o arquivo master do projeto e apenas as fontes adicionais necessárias para a tarefa. Consultar no log, no registro de testes e nas evidências existentes o que já foi verificado, em qual revisão e ambiente, antes de repetir investigação ou execução. Resultado anterior pode ser reutilizado quando ainda se aplica; mudanças de código, dados, dependências, ambiente ou critérios podem exigir nova validação.

Antes de pesquisar novamente, criar, modificar ou executar, identificar o projeto e consultar o estado, as instruções, decisões, pendências e operações já registradas. Verificar componentes, ferramentas, integrações e endpoints existentes, sua disponibilidade e autorização, antes de criar equivalentes. Reutilizar cache somente quando sua origem e validade ainda sustentarem a decisão; consultar o último checkpoint válido e confirmar efeitos anteriores antes de retomar. Checkpoint não autoriza reativar trabalho suspenso ou cancelado. Usar o `AGENTS.md` do projeto como índice de orientação quando adotado, sem criar cópias divergentes para ferramentas que possam apontar à mesma fonte.

Preservar a fonte única de verdade definida para cada domínio. No ambiente DÔBLA.dev atual, os arquivos oficiais de projetos permanecem nas pastas locais designadas; caches, snapshots e workspaces derivados não se tornam documentos oficiais. Não repetir ações de efeito externo sem conferir o estado e a autoridade aplicável.

Após uma mudança relevante, atualizar o estado corrente no arquivo master, registrar no log a ação e a evidência, e acrescentar ou atualizar o registro de testes quando houver validação. O cache é uma estratégia possível para evitar recomputação, com escopo, origem, validade e invalidação identificáveis. A V1 não exige um arquivo de cache nem um mecanismo universal.

Quando código versionado, versão ativa, dados operacionais e documentação divergirem, identifique qual fonte responde à pergunta da tarefa e investigue o desvio antes de concluir ou agir. Um resultado em cache perde validade também quando a fonte externa ou a regra que o produziu muda, mesmo que o prazo ainda não tenha vencido.

---

# 28. Colaboração humano–máquina

> **Tanto gente quanto agente.**

Fluxo de referência:

```text
plan
→ approve when needed
→ execute
→ verify
→ record
```

O grau de aprovação humana depende de risco, impacto, Empower, segurança, natureza da mudança e regras do projeto.

Não é necessário transformar toda ação em aprovação manual.

---

# 29. Multi-Agent, Router e Orchestration

O Forge V1 **orienta a progressão até ambientes Multi-Agent com Agents especializados e autonomia governada**. Isso é uma capacidade do framework, não uma obrigação de cada projeto. Um projeto pode permanecer com um Agent ou sem Agents quando sua necessidade for atendida. Ao dividir uma responsabilidade, exija ganho identificável de especialidade, contexto, Tools, permissions, Empower, isolamento, paralelismo ou revisão independente, com contratos e handoff claros.

Router/Triage, Orchestrator–Worker, Manager–Specialists, Handoff, Sequential, Parallel e Critic–Refiner são padrões de coordenação possíveis. Conductor pode corresponder a Orchestrator conforme o contexto, sem apagamento automático da nomenclatura DÔBLA. Task, Work Unit, Ownership e Lease são mecanismos opcionais para casos que os justifiquem. Não há componente Orchestrator universal obrigatório.

Coordenação e autonomia são eixos distintos. Workflows dinâmicos podem ampliar a capacidade de uma equipe, mas operam dentro de Empower, permissions, budget, Tools autorizadas, stop conditions, Sensors, HITL e fallback. Trechos determinísticos continuam válidos quando oferecem melhor previsibilidade. O [roteiro de Camadas de Aplicação](evolucao/CAMADAS_DE_APLICACAO.md) orienta a progressão proporcional.

---

# 30. DÔBLA Welcome

O conceito de ponto de entrada previsível continua válido.

Na V1, o próprio documento master do Forge pode exercer esse papel, ou um arquivo mínimo pode apontar para a fonte normativa.

Um Welcome não deve duplicar a doutrina.

Sua função é indicar o que é o DÔBLA, onde está a fonte normativa, onde começar, quais arquivos são fontes e quais são auxiliares, e qual versão está em uso.

---

# 31. V1 — o que deve existir

A V1 deve ser **pequena, coerente e utilizável**.

Capacidades mínimas conceituais:

1. fonte normativa do Forge;
2. Adaptabilidade;
3. definição de Cell;
4. Agent como Cell especial;
5. contratos e fronteiras;
6. Empower conceitual;
7. segurança e secrets;
8. rastreabilidade;
9. Log × Checkpoint;
10. Git/GitHub para estado técnico versionado;
11. Source of Truth por domínio de dado;
12. organização documental previsível;
13. Adaptation e Conformance em nível conceitual;
14. regras contra overengineering;
15. Learning local e promoção deliberada de conhecimento generalizável;
16. distinção entre Command, Skill, Subset, Tool, Plugin e MCP;
17. orientação para Harness, Sensors, SDD, Multi-Agent, Loop e Graph;
18. modelo de sete Camadas de Aplicação, sem impor todas a cada projeto.

---

# 32. O que não construir antecipadamente na V1

Não implementar por padrão:

- parser completo de Commands;
- Router obrigatório para todos os projetos;
- Orchestrator/Conductor universal;
- Task engine;
- Work Unit formal;
- Lease;
- Ownership distribuído;
- Project State global;
- equipe Multi-Agent sem responsabilidades próprias;
- plugin system genérico;
- microservices sem necessidade;
- múltiplos provedores sem caso real;
- Learning autoaplicável;
- self-modification;
- multi-tenancy completo;
- abstrações sem problema real e justificativa de uso.

Router, Orchestrator, Workers e mecanismos de recuperação podem ser adotados onde houver problema e contrato claros. A V1 não os impõe como infraestrutura universal.

---

# 33. Checklist de Cell

Antes de definir algo como Cell, verificar:

### Responsabilidade
- Existe responsabilidade principal clara?
- Há poucos motivos coerentes para mudar?

### Fronteira
- É possível dizer onde começa e termina?
- Seus detalhes internos podem permanecer privados?

### Serviço
- Presta ou consome serviços identificáveis?

### Contrato
- As interações externas podem ser descritas?
- Entradas, saídas e erros são previsíveis?

### Intercambiabilidade
- Sua implementação pode mudar sem reconstruir o restante?
- Outra Cell poderia ocupar sua função preservando o contrato?

### Isolamento
- Falhas internas ficam contidas?
- Dependências recebem apenas efeitos contratuais da falha?

### Complexidade
- Criar esta Cell resolve problema real?
- Estamos modularizando por necessidade ou estética?

---

# 34. Checklist de decisão arquitetural

Antes de uma decisão estrutural:

1. Qual é o problema real?
2. Ele existe hoje?
3. Qual é a solução mínima correta?
4. Qual é o custo futuro de mudar esta decisão?
5. Isso é núcleo ou periferia?
6. Há responsabilidade clara?
7. Existe contrato?
8. Algum detalhe interno está vazando?
9. Qual é o blast radius?
10. A solução preserva Adaptabilidade?
11. Há risco de overengineering?
12. Segurança proporcional foi considerada?
13. A mudança é observável?
14. Existe Source of Truth clara para os dados envolvidos?
15. A decisão pode permanecer específica do projeto em vez de virar regra do Forge?

---

# 35. Invariantes da V1

1. **Adaptabilidade é princípio-base.**
2. O Forge orienta; não impõe arquitetura concreta universal.
3. O macro e a base vêm antes dos micros.
4. Complexidade precisa de justificativa.
5. Cells possuem responsabilidades e fronteiras claras.
6. Cells não dependem de detalhes internos de outras Cells.
7. Comunicação entre Cells ocorre por contratos explícitos.
8. Cells devem preservar intercambiabilidade arquitetural quando viável.
9. Todo Agent é uma Cell especial.
10. Cells possuem hierarquia plana por padrão.
11. Autoridade adicional é explícita.
12. Empower não é implícito.
13. Agent não expande seu próprio Empower.
14. `force` não modifica Empower nem ultrapassa Security.
15. Falhas internas devem ser contidas na fronteira da Cell.
16. Infraestrutura técnica não vira Cell automaticamente.
17. Source of Truth operacional é definida no contexto do projeto.
18. Cópias derivadas não viram autoridade automaticamente.
19. Git/GitHub representa o estado técnico versionado quando adotado pelo projeto.
20. Log e Checkpoint têm funções diferentes.
21. Segredos não pertencem ao repositório comum.
22. Segurança é parte da arquitetura.
23. Mutações relevantes deixam rastro.
24. Learning não altera o framework silenciosamente.
25. Projetos existentes não precisam ser refeitos para “caber” no DÔBLA.
26. Referências de diretório e arquitetura nunca devem ser lidas como modelo obrigatório sem necessidade real.

---

# 36. Status dos conceitos

## 36.1 Base da V1

- Adaptabilidade;
- Base Evolutiva;
- Complexidade Justificada;
- Cells;
- Agent como Cell especial;
- contratos e portas;
- intercambiabilidade;
- isolamento de falhas;
- hierarquia plana;
- Empower conceitual;
- Security/DevSecOps;
- Source of Truth;
- Log × Checkpoint;
- Git/GitHub;
- rastreabilidade;
- organização documental;
- Adaptation;
- Conformance;
- Learning local por projeto;
- distinção entre Arquitetura da Solução e Arquitetura de Execução;
- sete Camadas de Aplicação como roteiro de auditoria e progressão;
- orientação para especialização Multi-Agent governada.

## 36.2 Definidos conceitualmente, implementação progressiva

- Commands;
- Security Commands;
- Snapshot/Backup/Rollback;
- Context Builder;
- Cache;
- telemetria de custos;
- Handoff;
- automações de auditoria;
- Skills, Subsets, Hooks e Sensors;
- Harness Engineering e Spec-Driven Development;
- Loop Engineering e Graph Engineering.

## 36.3 Deliberadamente adiados

- Router ou Orchestrator universal;
- Workers formais sem necessidade;
- Task/Work Unit;
- Project State;
- Ownership;
- Lease;
- execução Multi-Agent complexa sem demanda;
- governança avançada de elevação;
- provider routing completo.

---

# 37. Aplicação a projetos existentes

Um projeto existente pode adotar o DÔBLA de forma gradual e proporcional ao seu contexto. Não precisa ser refeito para se encaixar em uma árvore de arquivos ou em uma tecnologia específica. A adaptação deve preservar o trabalho vigente e registrar as decisões que realmente mudarem.

Ao aplicar o DÔBLA, consulte o estado, as fontes e o Learning **daquele projeto**. A tarefa não exige revisar outros projetos. Práticas locais validadas podem prevalecer nesse contexto por Adaptation registrada, sem alterar o framework ou impor refatoração a terceiros.

---

# 38. Evolução do Forge

A evolução deve ocorrer por:

```text
uso real
→ evidência
→ necessidade
→ proposta
→ validação
→ incorporação
```

Uma regra aprendida dentro de um projeto permanece naquele projeto até eventual decisão deliberada de generalizá-la. Os registros gerados ao aplicar a V1 poderão fundamentar versões posteriores. A evolução do Forge requer decisão explícita do operador, avaliação do alcance e dos limites, revisão da fonte normativa e registro versionado. Não ocorre como consequência automática do Learning local.

Decisões provisórias devem continuar identificáveis como provisórias.

O Forge deve permanecer versionado.

---

# 39. Disciplinas e Camadas de Aplicação

Prompt Engineering, Context Engineering, Agent Architecture, Harness Engineering, Multi-Agent Architecture, Loop Engineering, Graph Engineering e Spec-Driven Development são disciplinas relacionadas, mas distintas. A V1 as documenta sem converter nomes de mercado em hierarquia rígida nem substituir os conceitos DÔBLA.

Harness é o ambiente operacional que reúne contexto, Tools, permissions, estado, controles, falhas e feedback em torno do modelo. **Sensors** fornecem sinais verificáveis após ações, como testes, validação de esquema, compilação ou métricas; guias e contratos orientam antes da ação. **Loop Engineering** governa repetição, observação, convergência e parada com limites de tentativas e custo. **Graph Engineering** explicita nós, transições, ramificações e dependências quando um fluxo linear se torna insuficiente. **SDD** organiza especificação, planejamento, tarefas, implementação e convergência; ferramentas como Spec-Kit são opcionais.

As **sete Camadas de Aplicação** são um modelo de auditoria e progressão de um projeto: (1) Prompt Engineering, (2) Context Engineering, (3) Agent Architecture, (4) Harness Engineering, (5) Multi-Agent Architecture, (6) Loop Engineering e (7) Graph Engineering. Loop e Graph são capacidades complementares; a numeração não torna Graph dependente de Loop. Um projeto pode parar na menor arquitetura que resolva seu problema. O Forge deve oferecer orientação para todas as camadas, incluindo a direção Multi-Agent, sem instalá-las por padrão em cada projeto.

Audite cada camada com evidência de aplicação real e classifique-a como aplicada, parcial, ausente, não justificada agora ou excessiva. Determine a próxima mudança pelo problema, benefício, custo, dependências, validação e rollback, não pelo número da camada. O [roteiro de Evolução](evolucao/CAMADAS_DE_APLICACAO.md) é a referência de aplicação; os guias de cada área detalham seus contratos.

---

# 40. Síntese

O DÔBLA Forge busca uma arquitetura que seja:

- adaptável;
- modular;
- compreensível;
- intercambiável;
- segura;
- observável;
- rastreável;
- evolutiva;
- reversível;
- econômica em contexto;
- apropriada para humanos e Agents.

Ele não procura a arquitetura mais sofisticada.

Ele procura uma arquitetura que possa continuar sendo compreendida e alterada quando ferramentas, fornecedores, Agents e requisitos inevitavelmente mudarem.

> **Simples no que pode ser simples. Rigoroso no que precisa ser estável. Adaptável ao que pertence a cada projeto.**

---

# 41. Regra final da V1

Quando houver dúvida entre criar uma estrutura nova e preservar simplicidade:

1. proteja princípios com alto custo de mudança;
2. preserve fronteiras;
3. escolha a menor solução correta;
4. registre a decisão;
5. deixe a experiência real determinar o próximo passo.

**A V1 existe para começar a construir, não para antecipar a versão final do DÔBLA.**
