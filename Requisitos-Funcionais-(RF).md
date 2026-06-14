# RF 1 – Cadastro de Transações (Ganhos e Gastos)

**Descrição:**  
O sistema deve permitir que o usuário insira o valor, a data e o nome do cliente ou fornecedor da transação.

**Classificação:** Funcional

**Referências:** HdU 1, HdU 2, RdN 1 e RdN 2

### Critério de Aceitação (Gherkin)

```gherkin
Cenário: Cadastrar transação válida
Dado que o usuário está na tela de cadastro de transações
Quando informar um valor positivo
E informar uma data válida
E informar o nome do cliente ou fornecedor
E solicitar o salvamento da transação
Então o sistema deve salvar o registro com sucesso
```

```gherkin
Cenário: Impedir cadastro com valor inválido
Dado que o usuário está na tela de cadastro de transações
Quando informar um valor menor ou igual a zero
E solicitar o salvamento da transação
Então o sistema deve exibir uma mensagem de erro
E não deve salvar o registro
```

```gherkin
Cenário: Impedir cadastro sem data
Dado que o usuário está na tela de cadastro de transações
Quando deixar o campo data em branco
E solicitar o salvamento da transação
Então o sistema deve exibir uma mensagem de erro
E não deve salvar o registro
```

---

# RF 2 – Categoria de Gastos

**Descrição:**  
O sistema deve oferecer uma lista de categorias para que o usuário classifique cada despesa.

**Classificação:** Funcional

**Referências:** HdU 2 e RdN 3

### Critério de Aceitação (Gherkin)

```gherkin
Cenário: Salvar despesa com categoria válida
Dado que o usuário está cadastrando uma despesa
Quando selecionar uma categoria da lista disponível
E informar os demais dados obrigatórios
E solicitar o salvamento
Então o sistema deve salvar a despesa com sucesso
```

```gherkin
Cenário: Impedir salvamento sem categoria
Dado que o usuário está cadastrando uma despesa
Quando não selecionar nenhuma categoria
E solicitar o salvamento
Então o sistema deve exibir uma mensagem de erro
E não deve salvar a despesa
```

---

# RF 3 – Painel de Resumo de Lucro

**Descrição:**  
O sistema deve calcular automaticamente o saldo total (Receitas - Despesas) e exibir o resultado em um painel visual.

**Classificação:** Funcional

**Referências:** HdU 3

### Critério de Aceitação (Gherkin)

```gherkin
Cenário: Atualizar saldo após lançamento de receita
Dado que o usuário possui um saldo registrado
Quando cadastrar uma nova receita
Então o sistema deve recalcular o saldo total
E atualizar o valor exibido no painel de resumo
```

```gherkin
Cenário: Atualizar saldo após lançamento de despesa
Dado que o usuário possui um saldo registrado
Quando cadastrar uma nova despesa
Então o sistema deve recalcular o saldo total
E atualizar o valor exibido no painel de resumo
```

```gherkin
Cenário: Exibir saldo corretamente
Dado que existem receitas e despesas cadastradas
Quando o painel de resumo for exibido
Então o valor apresentado deve ser igual à soma das receitas menos a soma das despesas
```