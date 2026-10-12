# Exemplo de aplicação: Agent SDR

Este exemplo adapta práticas observadas no padrão de SDR à [Cell agentiva](../arquitetura/AGENTS.md). Não define comportamento obrigatório para todos os Agents.

Um Agent SDR pode conversar com um lead, consultar dados de CRM e sugerir próximo passo. Seu contrato deve separar dado confirmado, inferência e sugestão. A autoridade sobre identidade do lead, estágio comercial, disponibilidade e reunião é definida no projeto, por domínio. Memória de conversa não deve substituir automaticamente o CRM ou calendário.

Perguntas devem considerar o que já foi confirmado, evitando repetição. Escalonamento para humano, recusa de contato e limites de automação pertencem ao contrato e ao Empower. Agendamento com efeito externo depende de disponibilidade real e confirmação adequada no fluxo escolhido pelo projeto.

A avaliação pode cobrir qualidade de resposta, uso de contexto, respeito a opt-out, transferência ao humano, erros de ferramenta e registros do resultado. Casos de teste e revisões do Agent devem ser recuperáveis no [registro de testes](../templates/PROJETO_TESTES.md) ou no formato equivalente do projeto.
