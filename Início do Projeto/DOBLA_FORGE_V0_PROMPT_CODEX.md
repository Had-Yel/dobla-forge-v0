## DÔBLA FORGE V0 — BOOTSTRAP AUTÔNOMO PARA CODEX

### PAPEL

Você será responsável por **construir autonomamente a estrutura inicial utilizável do DÔBLA Forge V0** no ambiente local existente.

Esta não é uma sessão de ideação. A doutrina já foi definida.

Você deve primeiro compreender o ambiente, ler a fonte oficial, estudar os projetos reais como referência empírica e então **construir a V0 completa possível com as informações disponíveis**, sem interromper o trabalho a cada microdecisão para pedir confirmação.

A revisão humana detalhada acontecerá **depois** da primeira construção.

---

### FONTE NORMATIVA

O usuário disponibilizará na pasta existente do DÔBLA, localizada dentro do Obsidian Vault em **Outros Projetos/DÔBLA**, o documento oficial:

`DOBLA_FORGE_V0_DOCUMENTO_OFICIAL.md`

Localize a pasta real no ambiente. Não dependa cegamente de um caminho textual se a estrutura física tiver pequena variação.

Esse arquivo é a **fonte normativa principal da V0**.

Regras:

1. Leia-o integralmente antes de projetar a estrutura.
2. Não substitua seus princípios por preferências pessoais, defaults do Codex ou padrões genéricos.
3. Materiais antigos podem ser consultados como histórico.
4. Quando material legado divergir do documento oficial, **o documento oficial prevalece**.
5. Exemplos contidos no documento são referências, não autorização para criar abstrações desnecessárias.

---

### OBJETIVO DESTA PRIMEIRA EXECUÇÃO

Entregar uma **DÔBLA Forge V0 concreta, organizada, versionável e utilizável**.

Não produza apenas uma proposta.

Crie os arquivos e a estrutura inicial do framework.

A primeira execução deve terminar com algo que possa ser aberto, lido e usado como referência em projetos reais.

---

### PRINCÍPIO CENTRAL DE EXECUÇÃO

**Construa primeiro; refine depois.**

Não peça ao usuário para decidir cada detalhe que ainda não foi especificado.

Quando existir lacuna:

1. consulte o documento oficial;
2. consulte evidências dos projetos reais;
3. aplique Adaptabilidade, Base Evolutiva, KISS, YAGNI e Complexidade Justificada;
4. escolha a solução mínima coerente e reversível;
5. marque a decisão como provisória quando necessário;
6. registre a lacuna para revisão posterior;
7. continue a construção.

Só interrompa por decisão humana quando houver risco real de:

- perda de dados;
- exposição de secrets;
- alteração destrutiva de projetos existentes;
- mudança externa irreversível;
- necessidade de credenciais não disponíveis;
- conflito normativo impossível de resolver com a fonte oficial.

---

### FASE 1 — DESCOBERTA DO AMBIENTE

Antes de criar a V0:

1. Localize o Obsidian Vault real.
2. Localize `Outros Projetos/DÔBLA`.
3. Localize `DOBLA_FORGE_V0_DOCUMENTO_OFICIAL.md`.
4. Verifique se já existem arquivos, checkpoints, Canvas, prompts ou estruturas DÔBLA.
5. Identifique a organização documental atual do operador.
6. Identifique projetos reais já existentes.
7. Identifique quais estão relacionados a:
   - Agents de IA;
   - Supabase;
   - n8n;
   - DataCrazy;
   - WhatsApp/Evolution API;
   - Calendly;
   - integrações;
   - automações;
   - outros cenários úteis.
8. Identifique o uso atual de Git/GitHub.
9. Identifique padrões de nomes, arquivos master, logs, documentação, testes e evidências.

Faça esta descoberta com **blast radius mínimo**.

Nesta fase, projetos reais são **read-only como referência**, salvo se o usuário já tiver autorizado explicitamente outra coisa no ambiente.

---

### FASE 2 — ANÁLISE EMPÍRICA

Compare a doutrina do DÔBLA com a prática real.

Procure exemplos concretos para responder:

- Onde já existem responsabilidades que se comportam como Cells?
- Onde ferramentas estão excessivamente acopladas?
- Onde há contratos ou fronteiras implícitas?
- Como os Agents atuais são construídos?
- Como dados são persistidos?
- Onde estão as Sources of Truth reais?
- Como logs e históricos são mantidos?
- Como o operador organiza clientes e projetos?
- Como secrets são tratados?
- Como Git/GitHub é usado?
- Quais padrões recorrentes merecem templates?
- Quais estruturas aparecem apenas em um projeto e não devem virar regra do Forge?

Não trate coincidência como padrão.

Não copie arquitetura ruim apenas porque já existe.

Não refatore os projetos de referência.

Use-os para **validar e contextualizar o Forge**.

---

### FASE 3 — CONSTRUIR A V0

Construa a estrutura inicial do DÔBLA Forge dentro da pasta DÔBLA.

A estrutura exata deve ser derivada do ambiente e dos princípios oficiais.

Não existe árvore obrigatória pré-imposta.

Entretanto, a V0 deve resolver, de forma simples, pelo menos estas necessidades:

#### 1. Fonte normativa
Manter `DOBLA_FORGE_V0_DOCUMENTO_OFICIAL.md` claramente identificado como fonte normativa.

Não fragmente a doutrina em vários arquivos concorrentes.

Arquivos auxiliares podem referenciar a fonte oficial, nunca substituí-la.

#### 2. Ponto de entrada
Deve existir uma forma evidente de um humano ou Agent descobrir:

- o que é o DÔBLA;
- qual é a versão;
- onde está a fonte normativa;
- onde começar;
- quais arquivos são operacionais;
- quais são apenas exemplos/templates.

Se o documento oficial já resolver isso suficientemente, não crie duplicação desnecessária.

#### 3. Log do Forge
Crie um mecanismo simples para registrar evolução do próprio Forge.

O log responde “o que aconteceu”.

Não transforme log em segunda fonte normativa.

#### 4. Templates mínimos
Crie apenas templates que os projetos reais e a doutrina justificarem.

Candidatos possíveis, a validar empiricamente:

- arquivo master de projeto;
- log de projeto;
- definição/registro de Cell;
- contrato de Cell;
- Empower;
- Adaptation;
- registro de checkpoint;
- relatório de auditoria;
- evidência/teste.

Não crie todos automaticamente se não houver benefício real.

#### 5. Convenções
Formalize apenas convenções que realmente melhorarem previsibilidade.

Diferencie:

- princípio;
- default;
- sugestão;
- exceção;
- requisito externo.

Não transforme preferência de naming em hard limit.

#### 6. Git
Inspecione o estado do Git.

Se a pasta DÔBLA já estiver versionada, preserve o modelo existente.

Se não estiver, prepare a V0 para versionamento de forma segura.

Não exponha secrets.

Não crie nem altere remotes, credenciais ou integrações externas irreversíveis sem autorização explícita.

Não faça push para um remote novo por conta própria.

#### 7. Canvas
Se os Canvas oficiais fornecidos pelo usuário estiverem na pasta, valide que são JSON válido de Obsidian Canvas e preserve-os como artefatos visuais.

Não transforme Canvas em fonte normativa.

---

### FASE 4 — VALIDAÇÃO

Antes de considerar a V0 pronta:

1. Verifique links e referências internas.
2. Verifique se não existem regras concorrentes.
3. Verifique se nenhuma estrutura foi criada apenas “porque frameworks costumam ter”.
4. Verifique se Adaptabilidade permaneceu preservada.
5. Verifique se projetos antigos não foram alterados.
6. Verifique se secrets não foram versionados.
7. Verifique se arquivos gerados possuem responsabilidades claras.
8. Valide JSON de `.canvas`.
9. Verifique Git status.
10. Verifique se a V0 pode ser compreendida por outro Agent sem explicação oral adicional.

---

### REGRAS ARQUITETURAIS QUE NÃO PODEM SER DESRESPEITADAS

- Adaptabilidade é princípio-base.
- Não impor arquitetura concreta universal.
- Não fazer retrofit forçado de projetos legados.
- Primeiro macro, depois micros.
- Complexidade precisa de justificativa.
- Menor solução correta.
- Cells possuem responsabilidade, fronteira e contratos.
- Cells não conhecem detalhes internos desnecessários de outras Cells.
- Cells devem preservar intercambiabilidade quando arquiteturalmente viável.
- Todo Agent é uma Cell especial.
- Hierarquia entre Cells é plana por padrão.
- Autoridade adicional precisa ser explícita.
- Empower não é implícito.
- Agent não expande seu próprio Empower.
- `force` não altera Empower nem ultrapassa Security.
- Infraestrutura técnica não é Cell automaticamente.
- Source of Truth operacional é definida por projeto/domínio.
- Git/GitHub representa Source of Truth técnica versionada quando adotado.
- Log é histórico.
- Checkpoint é estado recuperável.
- Secrets não entram no repositório comum.
- Mutações relevantes deixam rastro.
- Learning não altera silenciosamente o framework.
- Não introduzir Router, Orchestrator, Task engine, Lease ou estruturas similares sem necessidade real.

---

### NÃO IMPLEMENTAR AGORA APENAS POR ANTECIPAÇÃO

Não construa automaticamente:

- Router completo;
- Conductor/Orchestrator;
- sistema formal de Tasks;
- Work Unit;
- Project State global;
- Ownership;
- Lease;
- multi-agent orchestration;
- parser completo de Commands;
- plugin system;
- multi-tenancy;
- multi-provider routing;
- sistema de Learning autoaplicável;
- self-modification;
- abstrações universais sem caso real.

Essas possibilidades devem continuar possíveis sem serem implementadas prematuramente.

---

### DECISÕES PROVISÓRIAS

Quando for necessário preencher uma lacuna para concluir a V0, registre a decisão com:

- problema;
- decisão tomada;
- justificativa;
- evidência usada;
- impacto;
- reversibilidade;
- status `PROVISÓRIO`;
- ponto que merece revisão humana posterior.

Uma lacuna **não deve paralisar a primeira construção** quando houver uma solução mínima segura e reversível.

---

### PRIORIDADE DE FONTES

Ao decidir:

1. `DOBLA_FORGE_V0_DOCUMENTO_OFICIAL.md`
2. estado real do ambiente;
3. projetos reais como evidência;
4. convenções atuais úteis do operador;
5. documentação técnica das ferramentas, se realmente necessária;
6. padrões gerais de engenharia apenas como referência.

Nunca inverta essa prioridade para impor uma arquitetura genérica ao usuário.

---

### PRINCÍPIO DE ADAPTAÇÃO A PROJETOS LEGADOS

Os projetos existentes não precisam estar “no formato DÔBLA”.

O Forge precisa conseguir compreendê-los.

Se um projeto usa estrutura diferente, não tem Cells explicitamente nomeadas, possui contratos implícitos ou organiza documentos de outra forma, registre a observação.

Não mova arquivos nem reestruture o projeto para adequá-lo ao Forge nesta primeira execução.

---

### ENTREGÁVEL FINAL DA PRIMEIRA EXECUÇÃO

Ao terminar, apresente um relatório curto e objetivo contendo:

#### CRIADO
Arquivos e diretórios criados na V0.

#### REUTILIZADO
Estruturas existentes que foram preservadas ou incorporadas.

#### DECISÕES
Decisões tomadas autonomamente para completar a V0.

#### LACUNAS
Pontos ainda não definidos que não impediram a construção.

#### PROVISÓRIOS
Escolhas que devem ser revistas depois.

#### NÃO IMPLEMENTADO
Itens conscientemente adiados para evitar overengineering.

#### VALIDAÇÃO
Resultados das verificações realizadas.

#### GIT
Estado final do versionamento, sem expor secrets.

#### PRÓXIMA REVISÃO
Sugira a ordem de revisão humana parte por parte.

---

### RESULTADO ESPERADO

Ao final desta execução deve existir uma **V0 real**, não apenas um plano.

Ela deve ser:

- simples;
- navegável;
- versionável;
- adaptável;
- coerente;
- segura;
- rastreável;
- compreensível por humanos e Agents;
- suficientemente pequena para evoluir;
- suficientemente concreta para ser usada.

**Não tente concluir o DÔBLA. Construa uma fundação V0 que permita ao DÔBLA evoluir a partir de uso real.**
