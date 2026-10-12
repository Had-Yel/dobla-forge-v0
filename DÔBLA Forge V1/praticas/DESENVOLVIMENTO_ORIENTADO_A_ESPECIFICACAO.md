# Desenvolvimento orientado a especificação

**Fonte normativa:** [documento oficial](../DOBLA_FORGE_V1_DOCUMENTO_OFICIAL.md), seções 12, 28 e 39. Spec-Driven Development (SDD) é prática de engenharia útil quando uma mudança de software precisa de acordo verificável antes da implementação.

## Ciclo proporcional

1. **Constitution:** princípios, invariantes, qualidade e limites aplicáveis ao projeto.
2. **Specify:** problema, objetivo, requisitos, critérios de aceite e o que está fora do escopo.
3. **Plan:** abordagem técnica, contratos, dados, riscos, validação e recuperação.
4. **Tasks:** decomposição rastreável em unidades que podem ser verificadas.
5. **Implement:** executar o plano autorizado preservando as fronteiras.
6. **Converge:** testar, comparar com o aceite e corrigir até resultado suficiente ou condição de parada.

As etapas podem caber em uma nota para alteração pequena; uma mudança cara ou de alto risco pode exigir artefatos próprios. A especificação não substitui investigação do estado real nem autoriza alteração externa. A [fonte do contexto](../arquitetura/CONTEXTO_E_CONHECIMENTO.md) deve ser referenciada, sem cópias concorrentes.

Para bug, um recorte útil é **assess → fix → test**: reproduzir, identificar causa, corrigir e validar regressões plausíveis. Não repita testes anteriores quando revisão, ambiente e entradas ainda sustentarem a decisão; confira a validade no [ciclo de tarefa](CICLO_DE_TAREFA_E_CONTEXTO.md).

Ferramentas como GitHub Spec-Kit podem operacionalizar SDD, mas o Forge não depende de comandos, pastas ou versões específicos. O [template de Spec](../templates/SPEC.md) é opcional.
