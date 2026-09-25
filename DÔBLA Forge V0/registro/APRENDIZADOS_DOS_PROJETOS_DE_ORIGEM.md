# Aprendizados dos projetos de origem

Este registro documenta a leitura histórica usada para completar lacunas da V0. Não é fonte normativa, diagnóstico do estado atual dos clientes nem roteiro que um projeto futuro precise consultar. As regras vigentes estão no [documento oficial](../DOBLA_FORGE_V0_DOCUMENTO_OFICIAL.md) e os detalhes aplicáveis nos guias. Os projetos de origem permaneceram somente em leitura; nenhum valor sensível é reproduzido aqui.

## Escopo e limites

- **ISESMT é um cliente com vários projetos**, incluindo Database/CRM, integrações de vendas, backup, Dashboard e WebChats com IA. O conjunto mostra a passagem de workflows n8n exercendo funções de backend para responsabilidades também implementadas em banco e funções Supabase. Isso descreve a trajetória observada, não uma migração obrigatória para projetos DÔBLA.
- **DCC é outro cliente**, com Anotaqui App e IA SDR. Os dois registram decisões distintas; a IA SDR é posterior e não precisa representar práticas que já existissem no Anotaqui.
- **Canastra** foi um chatbot simples dentro de uma plataforma. Seus Canvas ajudam a entender aquele fluxo, mas não fundamentam exigências gerais de Cells, Router ou integrações.
- A varredura cobriu inventário, conteúdo textual, documentos, logs, código, fluxos, planilhas e relatórios legíveis. Arquivos de mídia e executáveis foram apenas inventariados; pastas de segredos ficaram fora da leitura. Cópias e snapshots foram usados para reconstruir a cronologia, sem serem tratados como versões vigentes por padrão.

## Trajetória e regras extraídas

| Evidência histórica | Aprendizado para a V0 | Local de aplicação |
| --- | --- | --- |
| Em **ISESMT Database/CRM**, os registros de eventos, status consolidados e sincronização com CRM tinham funções diferentes. Uma regra de compra foi corrigida depois de confrontada com eventos reais. Reimportações precisavam evitar efeitos de compra nova. | Definir a autoridade de cada dado; separar evento causal, estado derivado e replay; registrar regra substituída e validação. | [Backend e integrações](../praticas/BACKEND_E_INTEGRACOES.md) e [Learning](../evolucao/LEARNING.md). |
| Nos **WebChats ISESMT**, mensagens aceitas por um fluxo nem sempre apareciam no destino. Busca, criação e reconsulta de lead/conversa, aliases e testes nos dois sentidos reduziram duplicações, sem provar que todo vínculo futuro estaria resolvido. | Declarar o nível real de evidência de uma entrega; tratar identidade ambígua e consistência tardia explicitamente. | [Observabilidade](../operacao/OBSERVABILIDADE.md) e [backend e integrações](../praticas/BACKEND_E_INTEGRACOES.md). |
| No **Dashboard/Backup ISESMT**, dados de negócio e execução operacional ficaram em responsabilidades separadas; processos longos exigiram controles de lote, retomada, limites e verificações. | Separar estado de negócio de mecanismos de execução e escolher filas, checkpoints ou recuperação de forma proporcional ao risco. | Princípios já existentes de Cells, Source of Truth, rastreabilidade e backend. |
| No **Anotaqui DCC**, mestre e log foram consolidados, enquanto auditorias distinguiram hipótese, correção, teste, publicação e efeito. Uma regra determinística foi necessária onde interpretação por IA não garantia dado correto. | Manter estado vigente separado do histórico; validar o efeito real; reservar decisões determinísticas a regras verificáveis do domínio. | [Ciclo de tarefa](../praticas/CICLO_DE_TAREFA_E_CONTEXTO.md) e [observabilidade](../operacao/OBSERVABILIDADE.md). |
| Na **IA SDR DCC**, código versionado, funções ativas, dados externos, mestre e log responderam por perguntas diferentes. A consulta a testes anteriores evitou uma alteração desnecessária; uma condição mutável no CRM exigiu rever informação armazenada em cache. | Conferir a fonte adequada à pergunta, comparar versão remota e ativa, reutilizar testes apenas enquanto válidos e invalidar cache quando a fonte mudar. | [Source of Truth](../arquitetura/ESTADO_E_SOURCE_OF_TRUTH.md) e [ciclo de tarefa](../praticas/CICLO_DE_TAREFA_E_CONTEXTO.md). |

Os documentos centrais consultados incluem `PROJETO DATABASE ISESMT`, `PROJETO INTEGRAÇÃO DATABASE-CRM ISESMT`, os projetos e logs `WEBCHAT IA`, `PROJETO BACKUP DATACRAZY ISESMT`, `PROJETO DASHBOARD ISESMT`, `PROJETO DCC APP - CONTROLE E HANDOFF`, `LOG_ANOTAQUI_DCC_APP`, `PROJETO IA SDR DCC - CONTROLE E HANDOFF` e `LOG_IA_SDR_DCC`. Relatórios e artefatos técnicos serviram para verificar limites dos relatos. Uma conclusão datada desses registros não confirma, por si só, o estado operacional presente.

## Fronteira entre Learning local e evolução do Forge

Cada projeto que usa o DÔBLA consulta seus próprios registros para decidir. Uma prática bem compreendida pode virar princípio **desse projeto** após uma única ocorrência, se problema, causa, aplicação, limites e validação estiverem claros. Quando divergir de um default do Forge, registre a Adaptation. O Forge não muda por esse ato. Registros gerados durante o uso da V0 poderão embasar uma V1, se o operador decidir revisá-la posteriormente.
