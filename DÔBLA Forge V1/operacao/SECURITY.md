# Security e DevSecOps

**Fonte normativa:** [documento oficial](../DOBLA_FORGE_V1_DOCUMENTO_OFICIAL.md), seções 16–18 e 35.

## Papel no Forge

Segurança participa do desenho da arquitetura: menor privilégio, menor exposição de dados, segregação de secrets, autoridade explícita, observabilidade, contenção de falhas e controles proporcionais ao risco. O ciclo conceitual vai de design, desenvolvimento e teste até observação, investigação, correção, validação e registro.

## Secrets e dados sensíveis

Chaves, tokens, senhas, credenciais e certificados não entram no código hardcoded, logs, prompts comuns, documento principal nem Git comum. Documentos devem apontar para a localização protegida ou responsável sem reproduzir valores. Quando necessário, o projeto pode manter um Security Vault fora da árvore operacional comum; a estrutura concreta é adaptável.

Cada Cell recebe só dados e acessos necessários à sua responsabilidade. Contratos também delimitam o que pode atravessar fronteiras. O alvo supervisionado não deve controlar nem acessar o mecanismo que o supervisiona.

Para Agent com autonomia, combine menor privilégio e Tool Permissions com Empower, limite de custo e tentativas, detecção de repetição sem progresso, parada, fallback humano e evidência suficiente para supervisão. Esses controles são proporcionais ao impacto; não significam uma infraestrutura idêntica em todos os projetos. Persona, Hook, Command ou modificador `force` não ampliam autorização.

## Resposta e contenção

O projeto deve definir como reconhecer e conter incidentes, preservar evidência autorizada e verificar a correção. `/kill`, `/restrict` e `/supervision` têm significados conceituais no Forge, descritos em [Commands](../governanca/COMMANDS.md); não são implementados automaticamente pela presença deste documento.

Antes de publicar ou compartilhar um repositório, revise arquivos e histórico quanto a material sensível. Regras de ignore reduzem exposição acidental, mas não substituem essa revisão.
