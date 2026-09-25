# DÔBLA — Princípios Fundamentais de Arquitetura

## 1. Objetivo deste documento

Este documento consolida os princípios arquiteturais fundamentais que devem orientar a construção e evolução do DÔBLA.

Ele não descreve uma implementação definitiva. Seu objetivo é registrar:

- os princípios que devem orientar decisões arquiteturais;
- o raciocínio por trás dessas decisões;
- as fronteiras que precisam ser preservadas;
- os critérios para decidir o que deve ser estável e o que deve permanecer flexível;
- regras para evitar acoplamento excessivo e overengineering;
- diretrizes para evolução incremental;
- implicações práticas para Cells, contratos, integrações, infraestrutura e organização do repositório.

Este material deve servir como contexto arquitetural para humanos e para agentes de desenvolvimento, especialmente o Codex.

O Codex deve interpretar estas diretrizes como **restrições arquiteturais e princípios de decisão**, e não como autorização para introduzir abstrações, camadas ou complexidade sem necessidade concreta.

---

# 2. Princípio central: custo de mudança

Uma das regras mais importantes do DÔBLA é avaliar decisões arquiteturais pelo **custo futuro de mudança**.

Quanto mais cara, estrutural e difícil de reverter for uma decisão, mais atenção ela merece antes de ser consolidada.

Quanto mais barata, local e reversível for uma decisão, menos esforço deve ser gasto tentando antecipar seu estado final.

## 2.1 Regra

> Quanto maior o custo de mudança futura, maior deve ser o cuidado arquitetural presente.

Exemplos de decisões potencialmente caras:

- forma como Cells se comunicam;
- modelo de contratos entre componentes;
- divisão de responsabilidades;
- persistência de estado central;
- modelo de identidade;
- fluxo de eventos;
- regras fundamentais de segurança;
- arquitetura de extensibilidade;
- dependências centrais entre módulos.

Exemplos de decisões mais baratas:

- biblioteca de logging;
- biblioteca de validação;
- utilitário específico;
- implementação visual;
- detalhes locais de formatação;
- ferramenta substituível na periferia.

O objetivo não é tornar toda a arquitetura rígida.

O objetivo é:

> aplicar rigidez onde a estabilidade estrutural é necessária e preservar flexibilidade onde ainda haverá aprendizado, experimentação e mudança.

---

# 3. Fronteiras de responsabilidade

Cada componente do DÔBLA deve possuir uma responsabilidade arquitetural clara.

Uma Cell, módulo ou serviço não deve conhecer detalhes internos de outros componentes além do necessário para cumprir seu contrato.

## 3.1 Responsabilidade

Responsabilidade significa:

> qual é a obrigação principal deste componente e por qual motivo ele deve mudar?

Um componente saudável tende a possuir poucos motivos coerentes para mudança.

Um sinal de problema aparece quando o mesmo componente precisa mudar por causas independentes.

Exemplo:

- muda porque uma regra de negócio mudou;
- muda novamente porque um fornecedor externo mudou;
- muda novamente porque a persistência mudou.

Nesse caso, diferentes responsabilidades provavelmente foram misturadas.

## 3.2 Regra prática

Ao revisar uma Cell, perguntar:

> Qual é a única responsabilidade central que esta Cell precisa conhecer e executar bem?

Quanto mais difícil for responder, maior a probabilidade de existir mistura de responsabilidades.

---

# 4. Contratos entre componentes

Um contrato é a promessa mínima que um componente oferece a outros componentes.

O contrato descreve:

- o que entra;
- o que sai;
- o que é garantido;
- quais erros podem ocorrer;
- quais invariantes devem ser respeitadas.

O contrato **não deve expor como a implementação funciona internamente**.

## 4.1 Objetivo

O contrato deve permitir que a implementação interna seja alterada sem exigir mudanças nos consumidores.

Exemplos de contratos no DÔBLA:

- interfaces;
- schemas;
- payloads;
- eventos;
- comandos;
- queries;
- APIs internas;
- protocolos entre Cells.

## 4.2 Regra

> O interior pode mudar; a fronteira deve permanecer previsível.

## 4.3 Vazamento de implementação

Um contrato está vazando implementação quando começa a revelar detalhes que deveriam permanecer internos.

Exemplos:

- campos específicos do banco vazando para o domínio;
- objetos específicos do SDK de um fornecedor atravessando todo o sistema;
- IDs técnicos internos expostos como regra de negócio;
- detalhes de uma API externa tornando-se parte do contrato central.

Quanto mais detalhes internos vazam, menor a capacidade de substituir ou evoluir implementações.

---

# 5. Baixo acoplamento e alta coesão

## 5.1 Baixo acoplamento

Baixo acoplamento significa que um componente depende o mínimo possível de outros componentes.

Uma mudança local deve produzir o menor impacto possível fora da sua fronteira.

Pergunta útil:

> Se esta Cell mudar, quantas outras partes do sistema precisam mudar junto?

Se a resposta for “muitas”, existe um provável problema de acoplamento.

## 5.2 Alta coesão

Alta coesão significa que elementos relacionados à mesma responsabilidade permanecem próximos e organizados juntos.

Uma Cell coesa concentra uma capacidade bem definida.

Exemplo:

Uma Cell de autenticação não deveria conhecer regras internas de cobrança.

Ela pode fornecer uma identidade válida por contrato, enquanto a cobrança permanece responsabilidade de outro domínio.

## 5.3 Regra

> Cada Cell deve fazer poucas coisas, mas fazê-las de forma claramente definida.

---

# 6. Dependência em abstrações, não em implementações concretas

O núcleo do DÔBLA não deve depender diretamente de fornecedores ou tecnologias específicas quando essas tecnologias representam detalhes substituíveis.

Exemplo conceitual:

```text
Cell
 ↓
Storage
 ↓
SupabaseStorage
PostgresStorage
MemoryStorage
```

A Cell conhece `Storage`.

Ela não precisa conhecer diretamente Supabase, PostgreSQL ou outra implementação.

## 6.1 Aplicações naturais

Esta abordagem é especialmente útil em fronteiras como:

- banco de dados;
- armazenamento;
- modelos de IA;
- mensageria;
- autenticação;
- filas;
- serviços externos;
- e-mail;
- APIs de terceiros;
- automação;
- observabilidade.

## 6.2 DÔBLA com Supabase e n8n

Supabase e n8n não são substitutos diretos.

Supabase costuma atuar em capacidades como:

- banco de dados;
- autenticação;
- storage;
- backend.

n8n atua principalmente como:

- orquestrador;
- mecanismo de workflows;
- integração entre serviços.

O princípio arquitetural é que o DÔBLA não deve depender da forma específica como cada tecnologia executa uma capacidade.

Exemplo:

O núcleo pode expressar:

```text
PersistirLead
```

Uma implementação pode persistir diretamente no Supabase.

Outra solução pode publicar um evento tratado por um workflow n8n que encaminha o dado para outro sistema.

A regra de negócio permanece a mesma.

A implementação periférica muda.

---

# 7. Núcleo estável e periferia flexível

O DÔBLA deve distinguir explicitamente aquilo que constitui sua identidade daquilo que representa tecnologia, integração ou implementação substituível.

## 7.1 Núcleo estável

O núcleo tende a conter:

- regras fundamentais do framework;
- contratos;
- modelo conceitual de Cells;
- regras centrais de estado;
- invariantes;
- princípios de segurança;
- identidade e responsabilidades dos componentes;
- comportamento central;
- regras arquiteturais.

## 7.2 Periferia flexível

A periferia tende a conter:

- bancos específicos;
- Supabase;
- n8n;
- provedores de IA;
- canais;
- SDKs;
- APIs externas;
- adaptadores;
- detalhes de transporte;
- ferramentas específicas;
- integrações de clientes.

## 7.3 Teste conceitual

Perguntar:

> Se esta tecnologia desaparecer amanhã, o DÔBLA continua existindo?

Se a resposta for não, existe a possibilidade de um detalhe periférico estar acoplado demais ao núcleo.

## 7.4 Regra

> O núcleo define o que o DÔBLA é. A periferia define como ele se conecta ao mundo.

---

# 8. Confidencialidade e segurança como princípio arquitetural

A confidencialidade deve ser considerada desde o início da arquitetura, e não adicionada posteriormente como remendo.

Dados sensíveis devem ser protegidos:

- em trânsito;
- em repouso;
- durante processamento;
- em logs;
- em eventos;
- em backups;
- em integrações externas.

## 8.1 Em trânsito

Comunicações entre componentes devem utilizar mecanismos seguros apropriados, como TLS quando aplicável.

## 8.2 Em repouso

Dados sensíveis armazenados devem ser protegidos conforme o contexto e o nível de risco.

## 8.3 Segredos

Segredos não devem ser tratados como dados comuns.

Exemplos:

- tokens;
- chaves de API;
- senhas;
- credenciais;
- secrets de webhook;
- certificados.

Não devem ficar hardcoded no código nem circular desnecessariamente entre componentes.

## 8.4 Menor exposição

Cada componente deve receber somente os dados necessários para executar sua responsabilidade.

## 8.5 Relação com contratos

Um bom contrato não define apenas formato.

Ele também limita:

- quais dados podem atravessar uma fronteira;
- quem pode acessar esses dados;
- quais dados nunca deveriam sair de determinado contexto.

---

# 9. Princípio da Base Evolutiva

Este é um princípio explícito do DÔBLA.

O DÔBLA deve priorizar primeiro a visão macro e a base arquitetural.

Não deve tentar antecipar todos os detalhes, exceções, subcasos e possibilidades futuras de uma só vez.

## 9.1 Formulação

> Primeiro construir e proteger o macro: fundação, contratos, fronteiras e regras estruturais. Os detalhes e casos específicos são incorporados progressivamente conforme necessidades reais surgirem.

## 9.2 Objetivo

Evitar:

- tentar prever todos os micros;
- projetar para todos os cenários hipotéticos;
- adicionar abstrações sem uso concreto;
- tentar construir a “versão final” do sistema antes de validar sua evolução real.

## 9.3 Consequência

A arquitetura deve preservar caminhos de evolução sem implementar antecipadamente todo o futuro.

---

# 10. Overengineering

Overengineering é a introdução de complexidade maior do que a necessária para resolver o problema atual.

Pode aparecer como:

- abstrações excessivas;
- camadas demais;
- sistemas de plugins prematuros;
- mecanismos de fallback sem necessidade real;
- extensibilidade hipotética;
- generalização prematura;
- vários provedores antes de existir um segundo caso;
- arquiteturas distribuídas para problemas simples;
- eventos e filas onde uma chamada simples bastaria.

## 10.1 Diferença essencial

Existe uma grande diferença entre:

> preparar o sistema para crescer

e

> construir antecipadamente tudo que o sistema poderia vir a ser.

O DÔBLA deve fazer o primeiro.

Não o segundo.

---

# 11. KISS, YAGNI e design evolutivo

O DÔBLA adota, como apoio ao princípio contra overengineering:

## 11.1 KISS

**Keep It Simple**

Preferir a solução mais simples que resolva corretamente o problema.

## 11.2 YAGNI

**You Aren’t Gonna Need It**

Não implementar antecipadamente capacidades que existem apenas como hipótese futura.

## 11.3 Design evolutivo

Construir de maneira que seja possível evoluir depois sem tentar antecipar o desenho final.

---

# 12. Princípio da Complexidade Justificada

Nenhuma complexidade arquitetural deve existir sem uma necessidade, risco ou requisito identificável que a justifique.

## 12.1 Regra

Antes de adicionar:

- uma abstração;
- uma camada;
- uma fila;
- um cache;
- um agente;
- um fallback;
- um novo workflow;
- um sistema de plugins;
- um mecanismo de extensibilidade;

responder:

1. Existe um problema concreto que exige isso agora?
2. Qual é a solução mínima que resolve o requisito atual?
3. Se eu não implementar isso agora, será caro adicionar depois?
4. Estou respondendo a uma necessidade real ou tentando prever um cenário hipotético?
5. Essa complexidade reduz um risco concreto?
6. Posso apenas preservar um ponto de extensão e implementar a capacidade futuramente?

## 12.2 Regra operacional para agentes de desenvolvimento

O Codex não deve introduzir complexidade adicional apenas porque ela é tecnicamente elegante.

Toda complexidade relevante deve possuir uma justificativa arquitetural concreta.

---

# 13. Evolução incremental

O DÔBLA deve evoluir incrementalmente.

Isso significa:

1. construir uma base pequena e coerente;
2. observar o uso real;
3. identificar sinais concretos de dor;
4. refatorar apenas onde a necessidade surgiu;
5. preservar contratos e fronteiras sempre que possível.

## 13.1 Sinais reais de dor arquitetural

Exemplos:

- uma alteração local quebra várias partes;
- uma Cell precisa conhecer detalhes demais;
- contratos crescem continuamente;
- testes exigem levantar metade do sistema;
- um fornecedor externo aparece dentro do domínio;
- mudanças simples exigem refatorações amplas;
- múltiplas responsabilidades se acumulam;
- a mesma lógica aparece duplicada em várias partes.

Quando esses sinais aparecem, deve-se melhorar a arquitetura no ponto necessário.

Não é necessário redesenhar todo o sistema.

## 13.2 Regra

> Evoluir um ponto de cada vez, orientado por evidência concreta.

---

# 14. Substituibilidade

Componentes periféricos devem ser substituíveis sempre que essa substituição fizer sentido arquitetural.

Exemplos:

- trocar provedor de IA;
- trocar banco;
- trocar storage;
- trocar canal;
- trocar fornecedor de mensageria;
- trocar serviço externo.

Isso não significa que toda tecnologia precise ser imediatamente substituível.

Significa que o núcleo não deve ficar desnecessariamente dependente dela.

---

# 15. Modificabilidade

A arquitetura deve permitir que uma nova capacidade seja adicionada sem exigir mudanças espalhadas pelo sistema inteiro.

Uma boa medida de modificabilidade é observar o raio de impacto de uma mudança.

Quanto menor o número de componentes que precisam mudar conjuntamente, melhor tende a ser a separação arquitetural.

---

# 16. Isolamento de falhas

Falhas periféricas não devem derrubar o núcleo inteiro quando for tecnicamente possível isolá-las.

Exemplos:

- falha de um provedor de IA;
- indisponibilidade de integração;
- erro em um webhook;
- timeout de API;
- erro de uma Cell específica.

Cada cenário deve ser tratado proporcionalmente ao risco e à necessidade real.

Evitar construir mecanismos complexos de resiliência antes que exista justificativa operacional.

---

# 17. Observabilidade

Observabilidade deve ser prevista desde cedo porque costuma ser cara de adicionar quando o sistema já está espalhado.

A base deve permitir identificar:

- o que aconteceu;
- onde aconteceu;
- quando aconteceu;
- qual componente participou;
- qual correlação existe entre eventos;
- qual foi o resultado;
- qual foi o erro.

Isso pode envolver:

- logs estruturados;
- IDs de correlação;
- eventos;
- métricas;
- tracing;
- auditoria.

A implementação concreta pode evoluir.

A capacidade arquitetural de observação não deve ser ignorada.

---

# 18. Estado e fonte da verdade

Para cada dado importante deve existir clareza sobre:

- quem é responsável por ele;
- onde ele é persistido;
- quem pode modificá-lo;
- quem apenas o consulta;
- qual representação é considerada autoridade.

Evitar múltiplas fontes concorrentes do mesmo estado.

## 18.1 Regra

> Um dado importante deve possuir uma fonte de verdade claramente identificável.

---

# 19. Organização do repositório

A estrutura de diretórios deve refletir a arquitetura.

O repositório não deve ser apenas uma coleção de pastas técnicas.

Ao observar a árvore do projeto, deve ser possível compreender:

- o que é núcleo;
- o que é Cell;
- o que é contrato;
- o que é infraestrutura;
- o que é adaptador;
- o que é aplicação;
- o que é ferramenta.

## 19.1 Terminologia

A organização de pastas e arquivos pode ser chamada de:

- directory tree;
- project structure;
- repository structure.

Isso é diferente de **Git worktree**, que é um recurso do Git para trabalhar com múltiplas árvores de trabalho vinculadas ao mesmo repositório.

---

# 20. Modelos conhecidos de organização

## 20.1 Layer-based

Organização por camada técnica.

Exemplo:

```text
controllers/
services/
repositories/
models/
```

Vantagem:

- simples;
- familiar.

Risco:

- uma mesma funcionalidade fica espalhada em várias pastas;
- fronteiras de domínio ficam menos claras.

## 20.2 Feature-first / domain-first

Organização por funcionalidade ou domínio.

Exemplo:

```text
auth/
agents/
memory/
orchestration/
```

Cada domínio agrupa sua própria lógica.

Esse modelo tende a combinar bem com o conceito de Cells.

## 20.3 Clean / Hexagonal Architecture

Separa claramente:

- domínio;
- casos de uso;
- portas/contratos;
- adaptadores;
- infraestrutura.

Esse modelo traduz bem o princípio:

> núcleo estável, periferia flexível.

## 20.4 Monorepo por apps e packages

Útil quando existem múltiplas aplicações ou pacotes.

Exemplo:

```text
apps/
packages/
tooling/
docs/
```

## 20.5 Modelo híbrido

Projetos reais frequentemente combinam:

- organização por domínio;
- fronteiras hexagonais;
- estrutura de monorepo;
- packages reutilizáveis.

Para o DÔBLA, um modelo híbrido é conceitualmente adequado, desde que seja derivado das necessidades reais do projeto e não introduza complexidade prematura.

---

# 21. Exemplo conceitual de árvore do DÔBLA

Esta árvore é apenas uma referência conceitual.

Não deve ser aplicada automaticamente sem comparação com a estrutura existente.

```text
dobla/
├── core/
│   ├── domain/
│   ├── contracts/
│   ├── errors/
│   └── invariants/
│
├── cells/
│   ├── agents/
│   ├── memory/
│   ├── orchestration/
│   └── ...
│
├── adapters/
│   ├── databases/
│   ├── ai/
│   ├── automation/
│   ├── messaging/
│   └── external/
│
├── infrastructure/
│   ├── logging/
│   ├── telemetry/
│   ├── config/
│   └── security/
│
├── apps/
├── tests/
├── docs/
└── tooling/
```

A árvore final deve refletir as responsabilidades reais existentes no projeto.

---

# 22. Regra para localização de arquivos

Uma regra útil:

> A localização de um arquivo deve revelar sua responsabilidade arquitetural.

Se um arquivo aparentemente pode pertencer a muitas pastas diferentes, isso pode indicar que sua responsabilidade ainda não está bem definida.

O problema pode não ser a árvore.

Pode ser o componente.

---

# 23. Checklist para criação ou revisão de uma Cell

Antes de criar ou aprovar uma Cell:

### Responsabilidade

- Qual é a responsabilidade principal?
- Existe mais de um motivo independente para essa Cell mudar?

### Acoplamento

- Quantos outros componentes ela precisa conhecer?
- Ela conhece detalhes internos de outros componentes?

### Contrato

- O contrato é pequeno?
- O contrato é estável?
- O contrato expõe detalhes internos?

### Núcleo ou periferia

- Esta Cell contém regra central?
- Ou apenas operacionaliza uma tecnologia?

### Substituição

- Se o fornecedor mudar, esta Cell inteira precisa mudar?
- A mudança vaza para outras Cells?

### Testabilidade

- É possível testar a Cell isoladamente?
- O teste exige inicializar partes não relacionadas?

### Complexidade

- Existe necessidade real para esta arquitetura?
- Alguma abstração foi criada apenas para um cenário hipotético?

---

# 24. Checklist para decisões arquiteturais

Antes de uma decisão estrutural:

1. Qual problema estamos resolvendo?
2. Esse problema existe hoje?
3. Qual é o custo de não resolver agora?
4. Qual é o custo de mudar essa decisão no futuro?
5. Esta decisão pertence ao núcleo ou à periferia?
6. Estamos acoplando o domínio a uma tecnologia?
7. Existe um contrato claro?
8. Estamos expondo detalhes internos?
9. A solução mínima atende ao requisito?
10. Estamos fazendo overengineering?
11. Podemos preservar um ponto de extensão sem implementar tudo?
12. Como essa decisão será testada?
13. Como será observada?
14. Como falhas serão isoladas?
15. Existe uma fonte de verdade clara para o estado envolvido?

---

# 25. Invariantes arquiteturais recomendadas

Estas regras devem ser tratadas como candidatas a invariantes do DÔBLA:

1. O núcleo não depende diretamente de detalhes periféricos sem justificativa.
2. Cells não acessam detalhes internos de outras Cells.
3. Comunicação ocorre por contratos explícitos.
4. Contratos não devem vazar implementação.
5. Uma tecnologia externa não deve definir a identidade do DÔBLA.
6. Segredos não devem ser hardcoded.
7. Dados sensíveis devem possuir tratamento proporcional ao risco.
8. Uma nova abstração exige justificativa concreta.
9. Não criar extensibilidade hipotética sem caso real.
10. Preferir evolução incremental.
11. Minimizar blast radius de mudanças.
12. Cada estado importante possui uma fonte de verdade.
13. Cada Cell possui responsabilidade clara.
14. O repositório deve refletir as fronteiras arquiteturais.
15. O macro é definido primeiro; os micros evoluem conforme necessidade real.

---

# 26. Diretriz específica para o Codex

Ao trabalhar no DÔBLA, o Codex deve:

1. ler a arquitetura existente antes de propor alterações;
2. identificar a responsabilidade do componente afetado;
3. determinar se a mudança pertence ao núcleo ou à periferia;
4. preservar contratos sempre que possível;
5. evitar introduzir fornecedor externo no núcleo;
6. evitar abstrações sem necessidade concreta;
7. preferir a solução mínima correta;
8. limitar o blast radius;
9. não refatorar áreas não relacionadas;
10. justificar mudanças estruturais;
11. preservar a possibilidade de evolução sem implementar cenários hipotéticos;
12. respeitar confidencialidade, isolamento e fonte da verdade;
13. verificar se a estrutura de diretórios continua refletindo as responsabilidades;
14. considerar modificabilidade e testabilidade antes de consolidar decisões caras.

---

# 27. Perguntas que o Codex deve fazer internamente antes de propor uma solução

```text
Qual é o problema real?

Qual é a menor solução correta?

Estou alterando núcleo ou periferia?

Existe um contrato?

Estou vazando implementação?

Esta dependência precisa realmente existir?

Existe um motivo concreto para esta abstração?

Estou antecipando um futuro hipotético?

Se essa tecnologia desaparecer, o núcleo continua funcionando?

Qual é o blast radius desta alteração?

O componente continua testável isoladamente?

Quem é a fonte da verdade deste estado?

Estou tornando uma decisão barata desnecessariamente rígida?

Estou deixando uma decisão cara sem proteção arquitetural?
```

---

# 28. Síntese

A arquitetura do DÔBLA deve ser guiada por poucas ideias fortes:

- proteger decisões caras;
- manter decisões baratas reversíveis;
- definir responsabilidades claras;
- manter Cells coesas e pouco acopladas;
- comunicar componentes por contratos estáveis;
- proteger o núcleo de tecnologias externas;
- manter a periferia substituível;
- tratar segurança e confidencialidade como arquitetura;
- construir primeiro a base e o macro;
- adicionar detalhes conforme necessidades reais;
- evitar overengineering;
- justificar complexidade;
- evoluir incrementalmente;
- minimizar blast radius;
- estruturar diretórios de modo que reflitam a arquitetura.

O objetivo não é criar a arquitetura mais sofisticada possível.

O objetivo é construir uma arquitetura que continue compreensível, modificável e segura enquanto o DÔBLA cresce.

---

# 29. Princípio final

> O DÔBLA deve ser simples no que pode ser simples, rigoroso no que precisa ser estável e flexível no que inevitavelmente irá mudar.
