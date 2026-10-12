# Cells

**Fonte normativa:** [documento oficial](../DOBLA_FORGE_V1_DOCUMENTO_OFICIAL.md), seções 10, 11, 33 e 35.

## O que é

Uma Cell é uma unidade arquitetural com responsabilidade própria, fronteira identificável, serviços prestados e/ou requeridos e contratos explícitos nas interações externas. Seu interior pode evoluir sem obrigar outras partes a conhecer detalhes internos. Quando viável, outra Cell pode assumir a mesma função preservando contratos.

**Função e contrato definem a fronteira; ferramenta não define a Cell por si só.** Uma tabela, banco, Edge Function, SDK ou utilitário pode ser infraestrutura ou implementação interna. Uma plataforma externa pode ser Cell quando oferece uma capacidade independente no contexto daquele projeto. Contas ou instâncias isoladas da mesma plataforma podem ter fronteiras distintas.

## Quando reconhecer uma Cell

Verifique se existe responsabilidade principal clara, serviços identificáveis, fronteira que mantém detalhes privados, interação por portas e contratos, análise ou teste suficientemente isolado e benefício real em tratá-la como unidade independente. Não divida um módulo em sub-Cells apenas para preencher uma árvore. Uma divisão posterior pode surgir de responsabilidades observadas.

Se responsabilidades internas amadurecerem a ponto de terem fronteiras e contratos independentes, a **mitose arquitetural** pode gerar Cells pares. É consequência de evolução observada, não regra para o desenho inicial. Se a tecnologia da Cell mudar, sua responsabilidade deve continuar reconhecível sempre que isso for arquiteturalmente viável.

## Relação entre Cells

- Hierarquia é plana por padrão; capacidade técnica não concede autoridade sobre outra Cell.
- Uma Cell conhece os serviços e contratos de outra, não sua lógica interna.
- Falha interna deve ficar contida. Um consumidor pode receber erro, timeout ou indisponibilidade previstos pelo contrato.
- Substituição pode exigir trabalho técnico; o objetivo é evitar reconstrução ampla causada por detalhes internos vazados.

## Ao registrar uma Cell em um projeto

Descreva responsabilidade, fronteira, serviços, portas, contratos, dependências necessárias, Source of Truth dos estados relevantes, efeitos de falha e validação. O [template de Cell e contrato](../templates/CELL_CONTRATO.md) é opcional. Para Agents, consulte [Agents](AGENTS.md) e [Empower](../governanca/EMPOWER.md).
