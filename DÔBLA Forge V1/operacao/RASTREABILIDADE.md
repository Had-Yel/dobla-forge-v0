# Rastreabilidade, log, checkpoint e Git

**Fonte normativa:** [documento oficial](../DOBLA_FORGE_V1_DOCUMENTO_OFICIAL.md), seções 18–20, 24.1–24.2 e 35.

## Funções distintas

| Artefato | Pergunta que responde |
| --- | --- |
| Log | O que aconteceu, quando, por quem, com qual resultado e referência? |
| Evidência | O que foi observado ou validado, em qual condição e com qual limite? |
| Checkpoint | Em que estado recuperável o projeto ficou? |
| Snapshot | Qual captura pontual foi preservada para comparação, auditoria ou recuperação? |
| Backup | Qual cópia foi preservada para recuperação? |
| Git | Qual é o estado técnico versionado, quando adotado? |
| Source of Truth operacional | Qual sistema ou registro é autoridade para um dado do domínio? |
| Registro de testes | O que foi validado, em qual revisão e ambiente, com qual resultado e limite? |

Uma mutação relevante deixa rastro referenciado. O log é histórico; não precisa reproduzir o estado inteiro. O documento principal do projeto descreve o contexto **corrente**. Commits ou tags podem servir como checkpoints técnicos, mas não capturam automaticamente dados externos.

Checkpoint é um marco **semântico**: decisão vigente, estado recuperável, pendências, evidências e próximo passo. Um commit pode sustentá-lo, mas o hash sozinho não explica esse estado. Índices apontam para registros; não substituem a fonte canônica. Distinguir aceite intermediário de efeito final ao registrar evidência.

## Captura e recuperação

Snapshot captura um escopo pontual; backup preserva estado relevante para recuperação. Nem toda cópia intermediária precisa ser mantida indefinidamente. Antes de rollback, o princípio padrão é preservar o estado atual, desfazer, validar e registrar. O humano pode decidir explicitamente por `no-preserve`; mesmo assim o rollback deixa rastro.

## Registro mínimo útil

Para uma mudança relevante, identifique escopo, ação, resultado, validação, responsável ou ator e referência ao artefato/checkpoint. Evite secrets e dados pessoais desnecessários. O [template de log](../templates/PROJETO_LOG.md) é opcional; a forma concreta depende do projeto.

Ao reutilizar teste anterior, verifique revisão, ambiente, entrada, limite e mudanças posteriores. O [template de testes](../templates/PROJETO_TESTES.md) oferece um formato inicial; cache e evidência antiga não substituem validação quando já não refletem o estado atual.
