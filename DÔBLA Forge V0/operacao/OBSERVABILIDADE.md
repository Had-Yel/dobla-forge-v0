# Observabilidade

**Fonte normativa:** [documento oficial](../DOBLA_FORGE_V0_DOCUMENTO_OFICIAL.md), seções 18, 26–27 e 35.

## Capacidade esperada

A arquitetura deve permitir responder: o que aconteceu, onde, quando, qual componente participou, qual foi o resultado, qual erro ocorreu e como eventos relacionados podem ser correlacionados. Isso apoia operação, debug, auditoria, supervisão e recuperação.

## Implementação proporcional

Logs estruturados, IDs de correlação, eventos, métricas, tracing e auditoria são possibilidades. Um projeto pequeno pode começar com registros simples; um sistema distribuído pode precisar de correlação mais robusta. O Forge não exige uma pilha universal de telemetria.

Observação deve respeitar fronteiras e confidencialidade: não copiar secrets para logs, não expor dados além do necessário e proteger evidências sensíveis de supervisão. Registre mutações importantes com referência suficiente para reconstruí-las sem transformar o log em segunda fonte de estado.

## Declarar o que foi comprovado

Um desenho, um arquivo importável, um commit, uma publicação, uma versão ativa, uma resposta de aceite e o efeito percebido pelo destinatário são evidências diferentes. Marque a etapa realmente verificada, a fonte e a pendência. Resposta de sucesso de uma API não prova, por si só, que o consumidor recebeu, viu ou usou o resultado. Em processos assíncronos, consulte o estado de autoridade ou execute uma observação de ponta a ponta quando o risco exigir.

## Teste de clareza

Para um fluxo importante, imagine uma falha em uma Cell. É possível identificar a etapa, o contrato envolvido, o efeito visto pelo consumidor e a fonte do estado afetado? Se não, acrescente a menor informação de observação que resolva essa lacuna.
