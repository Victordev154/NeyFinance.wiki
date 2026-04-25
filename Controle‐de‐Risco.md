## Controle de Risco baseado em Testes

### Teste 1 – Validação de criação de transação
- Descrição: Verificar se o sistema impede valores inválidos ou campos vazios
- Modo de falha: Valor incorreto

### Teste 2 – Teste de persistência
- Descrição: Garantir que a transação é salva corretamente no banco
- Modo de falha: Não salva

### Teste 3 – Validação de login
- Descrição: Verificar se o sistema permite acesso apenas com credenciais válidas e bloqueia acessos inválidos.
- Modo de falha controlado: Falha no processo de autenticação

### Teste 4 – Teste de listagem
- Descrição: Verificar se os dados são carregados corretamente
- Modo de falha: Não carrega dados

### Teste 5 – Teste de exclusão
- Descrição: Garantir que apenas o item correto é removido
- Modo de falha: Deleta errado