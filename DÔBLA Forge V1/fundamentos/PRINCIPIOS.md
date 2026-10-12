# Fundamentos do DÔBLA Forge

**Fonte normativa:** [documento oficial](../DOBLA_FORGE_V1_DOCUMENTO_OFICIAL.md), seções 1–9, 31, 34–35 e 39–41. Este guia serve para aplicar os princípios; em divergência, prevalece a fonte normativa.

## Identidade e alcance

O Forge orienta a construção, evolução, operação e auditoria de projetos que podem combinar software, integrações, automações e Agents. Ele fornece critérios, fronteiras e protocolos; cada projeto decide sua implementação. Um projeto anterior ao Forge pode adotar princípios úteis sem refazer sua arquitetura para “parecer DÔBLA”.

## Princípios que guiam decisões

| Princípio | Aplicação prática |
| --- | --- |
| Adaptabilidade | Ajustar estrutura, ferramentas e controles ao domínio e ao risco do projeto, preservando as invariantes. |
| Base Evolutiva | Proteger primeiro objetivo, responsabilidades, fronteiras, contratos e segurança; detalhar casos específicos com evidência de uso. |
| Complexidade Justificada | Antes de criar camada, Agent, fila ou mecanismo, identificar problema real e comparar com a menor solução correta. |
| Custo de mudança | Dar mais rigor às escolhas difíceis de trocar depois, como contratos, autoridade e estado importante. |
| Coesão e baixo acoplamento | Aproximar o que pertence à mesma responsabilidade e evitar que mudanças locais se espalhem. |
| Núcleo estável e periferia flexível | Manter identidade e regras centrais independentes, quando viável, de fornecedor, SDK ou canal específico. |
| Blast radius mínimo | Limitar os efeitos de mudanças e falhas à menor área possível. |

KISS e YAGNI apoiam essas decisões: implementar o necessário agora, preservando caminho de evolução sem construir todo o futuro antecipadamente.

Colaboração humano–máquina, aprendizado acumulativo, eficiência de execução e de contexto, organização, rastreabilidade, segurança desde a concepção, adaptabilidade e autonomia progressiva compõem a direção da V1. Nenhum deles elimina os outros: a autonomia exige limites; eficiência não elimina evidência; organização não justifica burocracia. Context Engineering é uma disciplina aplicada a essa direção, não um fundamento isolado.

O [mapa DÔBLA ↔ mercado](MAPA_DOBLA_MERCADO.md) relaciona nomes sem substituir a identidade do Forge. O [roteiro de sete camadas](../evolucao/CAMADAS_DE_APLICACAO.md) ajuda a escolher a menor aplicação útil para cada projeto.

## Roteiro curto para uma decisão arquitetural

1. Qual problema existe hoje e qual evidência o demonstra?
2. Qual é a menor solução correta? O que custaria mudar depois?
3. A decisão altera núcleo, fronteira, contrato, autoridade, estado ou apenas detalhe periférico?
4. Quem é Source of Truth dos dados envolvidos? Como observar e validar o resultado?
5. A solução pode continuar específica deste projeto ou já há evidência suficiente para propor regra do Forge?

O checklist completo e as invariantes estão nas seções 34 e 35 do documento oficial. Este roteiro não as substitui.
