# Controle de Risco Baseado em Testes

## Teste 1 – Validação de Criação de Transação

**Modo de Falha Controlado:** Aceitação de valor inválido ou ausência de campos obrigatórios.

### Critério de Aceitação (Gherkin)

```gherkin
Cenário: Rejeitar transação com valor inválido
Dado que o usuário está autenticado
Quando informar um valor menor ou igual a zero
E solicitar o cadastro da transação
Então o sistema deve rejeitar a operação
E retornar uma mensagem de validação
```

---

## Teste 2 – Teste de Persistência de Transação

**Modo de Falha Controlado:** Transação não salva no banco de dados.

### Critério de Aceitação (Gherkin)

```gherkin
Cenário: Salvar transação com sucesso
Dado que o usuário está autenticado
Quando cadastrar uma transação com dados válidos
Então o sistema deve armazenar a transação
E a transação deve estar disponível para consulta posterior
```

---

## Teste 3 – Validação de Login

**Modo de Falha Controlado:** Falha no processo de autenticação.

### Critério de Aceitação (Gherkin)

```gherkin
Cenário: Realizar login com credenciais válidas
Dado que existe um usuário cadastrado
Quando informar e-mail e senha corretos
Então o sistema deve autenticar o usuário
E permitir acesso aos recursos protegidos
```

```gherkin
Cenário: Bloquear login inválido
Dado que existe um usuário cadastrado
Quando informar credenciais inválidas
Então o sistema deve negar o acesso
E exibir uma mensagem de erro
```

---

## Teste 4 – Teste de Listagem de Transações

**Modo de Falha Controlado:** Dados não carregados na consulta.

### Critério de Aceitação (Gherkin)

```gherkin
Cenário: Listar transações cadastradas
Dado que existem transações registradas para o usuário
Quando solicitar a listagem de transações
Então o sistema deve retornar os registros cadastrados
E exibir corretamente os dados armazenados
```

---

## Teste 5 – Teste de Exclusão de Transação

**Modo de Falha Controlado:** Exclusão incorreta de registros.

### Critério de Aceitação (Gherkin)

```gherkin
Cenário: Excluir transação selecionada
Dado que existe uma transação cadastrada
Quando solicitar a exclusão dessa transação
Então apenas a transação selecionada deve ser removida
E as demais transações devem permanecer inalteradas
```

# Relação entre Riscos e Testes

| Modo de Falha | Teste de Controle |
|---------------|-------------------|
| Aceitação de valor inválido | Teste 1 – Validação de criação de transação |
| Transação não salva | Teste 2 – Persistência |
| Falha de autenticação | Teste 3 – Login |
| Dados não carregados | Teste 4 – Listagem |
| Exclusão incorreta | Teste 5 – Exclusão |