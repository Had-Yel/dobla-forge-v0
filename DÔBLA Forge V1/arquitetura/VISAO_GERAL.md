# Visão geral da arquitetura

**Fonte normativa:** [documento oficial](../DOBLA_FORGE_V1_DOCUMENTO_OFICIAL.md), seções 4–13, 16, 29 e 35. Este é um mapa conceitual para aplicar o Forge a **um projeto**; não é uma arquitetura técnica obrigatória.

## Elementos e relações

```text
Projeto e seu domínio
├── responsabilidades que justificam Cells
│   ├── portas e contratos entre Cells
│   └── Agents: Cells especiais com limites próprios
├── dados e Source of Truth definidos por domínio
├── infraestrutura e adaptadores escolhidos pelo projeto
└── segurança, observabilidade e rastreabilidade em todo o fluxo
```

O núcleo reúne identidade do domínio, responsabilidades, invariantes, contratos e regras fundamentais de autoridade. A periferia pode conter banco, canal, SDK, provedor de IA, workflow ou outro detalhe técnico. A separação só precisa ser formalizada até o ponto em que reduza acoplamento e custo de mudança reais.

## Uma interação típica

Uma Cell pede um serviço a outra por uma porta autorizada. O contrato define dados, resultado, erros e permissões. A Cell consumidora não depende da lógica interna da fornecedora. Se um Agent tomar decisões ou executar ações além de sua função básica, a autoridade adicional precisa de [Empower](../governanca/EMPOWER.md) explícito. A fonte de verdade do estado alterado pertence ao domínio do projeto.

Falhas internas devem ser contidas na fronteira; consumidores podem perceber indisponibilidade contratual. Logs e evidências ajudam a reconstruir o ocorrido, sem transformar cópias em novas autoridades.

## Como desenhar a arquitetura de um projeto

1. Comece pelo objetivo, dados importantes e responsabilidades existentes.
2. Marque fronteiras e interações que precisam de contrato estável.
3. Classifique ferramentas e infraestrutura pelo papel real; não as converta automaticamente em Cells.
4. Registre autoridade, Source of Truth, segurança e observação dos efeitos relevantes.
5. Escolha a implementação mais simples que respeite essas fronteiras.

Veja [organização de projetos](ORGANIZACAO_DE_PROJETOS.md) para documentar o resultado.

## Duas perspectivas arquiteturais

**Arquitetura da Solução** descreve o produto ou sistema entregue: responsabilidades, Cells, Agents, módulos, portas, contratos, estado e integrações. **Arquitetura de Execução** descreve como humanos e Agents organizam o trabalho: contexto, arquivos de orientação, master, logs, evidências, versionamento, handoff e conhecimento reutilizável. KISS, YAGNI, custo de mudança, SSOT e complexidade justificada orientam ambas. A [Arquitetura de Contexto](CONTEXTO_E_CONHECIMENTO.md) detalha a segunda perspectiva.

Router e orquestração são padrões disponíveis quando justificáveis; a V1 [documenta a progressão Multi-Agent](../evolucao/ROUTER_E_ORQUESTRACAO.md) sem exigir esses componentes de todos os projetos.
