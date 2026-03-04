**RF 1 – Cadastro de Transações (ganhos e gastos)**
Descrição: O sistema deve permitir que o usuário insira o valor, a data e o nome do cliente ou fornecedor da transação.

Classificação: Funcional

Referências: HdU 1, HdU 2 e RdN 1, RdN 2

Critério de Aceitação: O sistema deve salvar o registro com sucesso se o valor for positivo e a data estiver preenchida. Caso contrário, deve exibir um alerta de erro.


**RF 2 – Categoria de Gastos**
Descrição: O sistema deve oferecer uma lista de categorias (Ex: Alimentação, Transporte...) para que o usuário classifique cada despesa.

Classificação: Funcional

Referências: HdU 2 e RdN 3

Critério de Aceitação: O usuário não deve conseguir salvar uma despesa sem selecionar uma categoria da lista pré-definida.


**RF 03 – Painel de Resumo de Lucro**
Descrição: O sistema deve calcular automaticamente o saldo total (Receitas menos Despesas) e exibir em um painel visual na tela inicial.

Classificação: Funcional

Referências: HdU 3

Critério de Aceitação: O valor exibido no painel deve atualizar instantaneamente após cada novo lançamento feito pelo usuário.