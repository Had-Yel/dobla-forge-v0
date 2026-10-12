# Organização de um projeto que usa o DÔBLA

**Fonte normativa:** [documento oficial](../DOBLA_FORGE_V1_DOCUMENTO_OFICIAL.md), seções 3.2, 24–25 e 37. Esta página descreve **o projeto que aplica o Forge**, não a árvore interna desta pasta do framework.

## Objetivo da organização

Uma pessoa ou Agent deve localizar com pouca busca o contexto corrente, as responsabilidades, os contratos, o histórico e as evidências. A estrutura física reflete as fronteiras reais do projeto. O DÔBLA não impõe árvore universal nem exige retrofit de projetos anteriores.

## Mínimo documental útil

- **Documento principal do projeto:** objetivo, arquitetura e decisões vigentes, estado corrente, riscos, pendências, referências e Source of Truth dos dados importantes.
- **Log separado quando útil:** histórico datado do que aconteceu; não compete com o estado corrente.
- **Contratos e Cells:** podem ser seções ou arquivos próprios conforme escala e quantidade de interações.
- **Evidências e checkpoints:** apontados a partir do documento principal ou log, sem duplicar dados sensíveis.
- **Registro de testes:** identifica revisão, ambiente, cenário e resultado já verificados, para reuso consciente em tarefas futuras. Pode ser seção ou arquivo existente.
- **Cache, se útil:** registra origem, escopo, validade e invalidação; não exige arquivo nem serviço próprio na V1.
- **Arquivo de orientação, se útil:** `AGENT.md`, `AGENTS.md` ou equivalente mostra onde encontrar fontes e limites; funciona como mapa, não como master duplicado.

## Exemplo de referência, não padrão obrigatório

```text
projeto/
├── PROJETO.md                 # contexto e estado corrente
├── LOG.md                     # histórico, se necessário
├── TESTES.md                  # evidências de validação, se útil
├── cells/                     # somente Cells reais
├── contratos/                 # se não couberem junto às Cells
├── integracoes/               # implementações e adaptadores existentes
└── evidencias/                # testes ou auditorias necessários
```

Um projeto pequeno pode precisar apenas do documento principal e de um log. Outro pode manter documentos por cliente, sistemas externos ou uma estrutura de código própria. A localização deve ajudar a inferir responsabilidade; nomes são defaults flexíveis, sujeitos ao ecossistema e à preferência operacional do projeto.

Separe o ambiente de código e operação da solução de uma base de conhecimento DÔBLA com informações reutilizáveis sobre clientes, pessoas ou ferramentas, quando essa base existir. Ligue por referências, sem copiar fatos vigentes entre pastas. Crie entidades, índices, metadados e IDs apenas quando ajudarem localização, automação ou identidade estável. Veja [Arquitetura de Contexto](CONTEXTO_E_CONHECIMENTO.md).

Ao iniciar nova tarefa, use o [ciclo de contexto](../praticas/CICLO_DE_TAREFA_E_CONTEXTO.md). Quando o projeto usa GitHub, confira o estado remoto e local; depois consulte o documento principal e a evidência anterior pertinente. Após mudar algo relevante, atualize o estado corrente, o log e os testes executados.

## Aplicação a projeto legado

Primeiro descubra onde estão seu documento de estado, logs, contratos, código, integrações e dados autoritativos. Mapeie as fronteiras implícitas. Acrescente apenas o que melhora clareza ou reduz risco; não mova arquivos por conformidade estética. [Adaptation e Conformance](../governanca/ADAPTATION_E_CONFORMANCE.md) ajudam a registrar diferenças intencionais.

Secrets e evidências sensíveis ficam fora do repositório comum. Git pode marcar checkpoints técnicos quando o projeto usa versionamento; ele não substitui a autoridade dos dados operacionais.
