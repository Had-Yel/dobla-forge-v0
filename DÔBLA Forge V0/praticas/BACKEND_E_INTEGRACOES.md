# Backend, dados e integrações

**Fonte normativa:** [documento oficial](../DOBLA_FORGE_V0_DOCUMENTO_OFICIAL.md), seções 4–13, 16–20 e 27. Aplicação tecnológica é escolha do projeto.

Comece pelo domínio: responsabilidades, dados importantes, autoridade de cada dado, operações, riscos e contratos. Separe regras de negócio de detalhes de provedores quando essa fronteira reduzir custo de mudança. Um adaptador pode traduzir um contrato externo para o contrato interno; ele não precisa virar uma Cell própria.

Quando uma operação altera estado, defina identidade, autorização, validação, tratamento de erro, rastro e comportamento diante de repetição. Idempotência, fila, inbox/outbox, transação, cache e reconciliação são mecanismos possíveis, adotados segundo risco e necessidade observada. Evite duas autoridades para o mesmo dado. Cópia ou espelho deve indicar sua fonte e como fica consistente.

Dados pessoais e segredos devem ser minimizados, e o acesso deve se limitar ao escopo necessário. Se o projeto tiver múltiplos clientes ou locatários, explicite isolamento e teste acessos cruzados. Mantenha contratos e mudanças de esquema versionáveis, valide regressões plausíveis e preserve evidência da execução.

Supabase, nomes de schemas, SQL, políticas de acesso e outros detalhes do padrão DCC são escolhas daquela implementação. Um projeto que use Supabase deve consultar a documentação atual do fornecedor antes de concretizá-las.
