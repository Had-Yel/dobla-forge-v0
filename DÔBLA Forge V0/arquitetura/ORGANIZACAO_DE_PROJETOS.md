# Organização de um projeto que usa o DÔBLA

**Fonte normativa:** [documento oficial](../DOBLA_FORGE_V0_DOCUMENTO_OFICIAL.md), seções 3.2, 24–25 e 37. Esta página descreve **o projeto que aplica o Forge**, não a árvore interna desta pasta do framework.

## Objetivo da organização

Uma pessoa ou Agent deve localizar com pouca busca o contexto corrente, as responsabilidades, os contratos, o histórico e as evidências. A estrutura física reflete as fronteiras reais do projeto. O DÔBLA não impõe árvore universal nem exige retrofit de projetos anteriores.

## Mínimo documental útil

- **Documento principal do projeto:** objetivo, arquitetura e decisões vigentes, estado corrente, riscos, pendências, referências e Source of Truth dos dados importantes.
- **Log separado quando útil:** histórico datado do que aconteceu; não compete com o estado corrente.
- **Contratos e Cells:** podem ser seções ou arquivos próprios conforme escala e quantidade de interações.
- **Evidências e checkpoints:** apontados a partir do documento principal ou log, sem duplicar dados sensíveis.

## Exemplo de referência, não padrão obrigatório

```text
projeto/
├── PROJETO.md                 # contexto e estado corrente
├── LOG.md                     # histórico, se necessário
├── cells/                     # somente Cells reais
├── contratos/                 # se não couberem junto às Cells
├── integracoes/               # implementações e adaptadores existentes
└── evidencias/                # testes ou auditorias necessários
```

Um projeto pequeno pode precisar apenas do documento principal e de um log. Outro pode manter documentos por cliente, sistemas externos ou uma estrutura de código própria. A localização deve ajudar a inferir responsabilidade; nomes são defaults flexíveis, sujeitos ao ecossistema e à preferência operacional do projeto.

## Aplicação a projeto legado

Primeiro descubra onde estão seu documento de estado, logs, contratos, código, integrações e dados autoritativos. Mapeie as fronteiras implícitas. Acrescente apenas o que melhora clareza ou reduz risco; não mova arquivos por conformidade estética. [Adaptation e Conformance](../governanca/ADAPTATION_E_CONFORMANCE.md) ajudam a registrar diferenças intencionais.

Secrets e evidências sensíveis ficam fora do repositório comum. Git pode marcar checkpoints técnicos quando o projeto usa versionamento; ele não substitui a autoridade dos dados operacionais.
