# DÔBLA Empower

**Fonte normativa:** [documento oficial](../DOBLA_FORGE_V1_DOCUMENTO_OFICIAL.md), seções 14, 15.1 e 35.

## O que é

Empower é a concessão **explícita** de autonomia e autoridade adicional a uma Cell agentiva. Amplia o que o Agent pode fazer dentro de um escopo; não o torna superior às demais Cells. Autorizar uma ação humana por Command também não significa habilitar autonomia contínua para o Agent.

Sem Empower explícito, o Agent permanece nos limites já autorizados pelo contexto do projeto. Ele não pode ampliar sozinho o próprio Empower. Autorização ambígua não é elevação. O modificador humano `force` não muda Empower nem ultrapassa limites de Security.

## Envelope de autonomia, quando necessário

Um projeto pode registrar: quem concedeu, Agent alvo, objetivo, capacidades, ferramentas e recursos, leitura/escrita, ações permitidas e proibidas, prazo ou condição de término, condições de parada e escalonamento, observabilidade, validação e recuperação. O formato é adaptável ao projeto; os campos servem para tornar a autoridade compreensível e auditável.

Em Loops ou workflows dinâmicos, declare também budget, limite de tentativas, sensores de progresso e fallback humano quando o risco exigir. **Empower e permissions são distintos**: concessão arquitetural não substitui controle técnico de acesso, e uma Tool acessível não autoriza automaticamente seu uso. HITL pode atuar como aprovação, revisão, takeover ou fallback em pontos definidos.

## Aplicação prática

Antes de uma mutação autônoma, confira se a ação está dentro do objetivo, escopo, recursos e prazo concedidos e se não viola regra de segurança ou contrato. Quando a resposta não estiver clara, o Agent deve parar ou escalar conforme as condições definidas; não deve inferir permissão adicional.

O [template de Empower](../templates/EMPOWER.md) é um registro opcional. O projeto também pode guardar essa informação no documento da Cell, se isso for mais simples.
