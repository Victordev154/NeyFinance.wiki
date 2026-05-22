# Documentação do Endpoint Testado

O endpoint principal testado no ciclo atual é responsável pelo gerenciamento de fluxos de caixa (entradas e saídas) do sistema NeyFinance.

### `POST /api/transacoes`
Realiza o cadastro de uma nova transação financeira no sistema.

#### Estrutura do Request Body (JSON)
* `valor` (Number, Obrigatório): Valor decimal da transação. Deve ser estritamente maior que zero.
* `data` (String, Obrigatório): Data no formato `YYYY-MM-DD`. Não pode ser nula ou vazia.
* `nome_envolvido` (String, Obrigatório): Nome do cliente ou do fornecedor associado à transação.
* `tipo` (String, Obrigatório): Define a natureza do fluxo de caixa. Valores aceitos: `GANHO` ou `GASTO`.
* `categoria` (String, Condicional): Obrigatório única e exclusivamente caso o parâmetro `tipo` seja igual a `GASTO`.

#### Exemplo de Payload Válido (Ganho)
```json
{
  "valor": 1500.00,
  "data": "2026-05-21",
  "nome_envolvido": "Cliente NeySilva",
  "tipo": "GANHO"
}