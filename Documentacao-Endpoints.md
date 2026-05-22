Markdown
# Documentação do Endpoint Testado

O endpoint principal testado no ciclo atual é responsável pelo gerenciamento de fluxos de caixa (entradas e saídas).

### `POST /api/transacoes`
Realiza o cadastro de uma nova transação financeira no sistema.

#### Estrutura do Request Body (JSON)
* `valor` (Number, Obrigatório): Valor decimal da transação. Deve ser estritamente maior que zero.
* `data` (String, Obrigatório): Data no formato `YYYY-MM-DD`. Não pode ser nula.
* `nome_envolvido` (String, Obrigatório): Nome do cliente ou fornecedor.
* `tipo` (String, Obrigatório): Define o fluxo. Valores aceitos: `GANHO` ou `GASTO`.
* `categoria` (String, Condicional): Obrigatório caso o `tipo` seja igual a `GASTO`.

#### Exemplo de Payload Válido (Ganho)
```json
{
---

### 3️⃣ Crie uma página chamada: `Implementacao-Postman`
*(Use este texto para responder à **Pergunta 3**)*

```markdown
# Implementação dos Testes no Postman

Os scripts abaixo foram inseridos na aba **Tests** de cada requisição na Collection do Postman para automatizar as validações das regras de negócio.

### Scripts de Automação de Teste

#### Script para Cenários de Sucesso (Ex: CT-01 e CT-05)
```javascript
pm.test("Status code deve ser 201 (Created)", function () {
    pm.response.to.have.status(201);
});

pm.test("Validar mensagem de sucesso e integridade dos dados", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData.mensagem).to.eql("Registro salvo com sucesso");
    pm.expect(jsonData.valor).to.be.above(0);
});
  "valor": 1500.00,
  "data": "2026-05-21",
  "nome_envolvido": "Cliente NeySilva",
  "tipo": "GANHO"
}