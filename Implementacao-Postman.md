# Implementação dos Testes Automatizados no Postman

Para a validação das regras de negócio do sistema NeyFinance, utilizamos o framework de testes nativo do Postman (baseado em JavaScript e na biblioteca Chai). Os scripts abaixo foram implementados na aba *Tests* das requisições para garantir que os Requisitos Funcionais (RF) e Regras de Negócio (RdN) sejam respeitados.

### 1. Validação de Cenários de Sucesso
Este script é aplicado em requisições de criação de transações (Ganhos e Gastos) com dados válidos. Ele valida o Status Code e se o valor salvo é positivo (conforme RdN 1).

```javascript
// Teste de Status Code 201 (Created)
pm.test("Status code deve ser 201", function () {
    pm.response.to.have.status(201);
});

// Validação da integridade dos dados retornados
pm.test("Validar se o valor salvo é positivo e maior que zero", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData.valor).to.be.above(0);
});

# Implementação dos Testes Automatizados no Postman

Para a validação das regras de negócio do sistema NeyFinance, utilizamos o framework de testes nativo do Postman (baseado em JavaScript e na biblioteca Chai). Os scripts abaixo foram implementados na aba **Tests** das requisições para garantir que os Requisitos Funcionais (RF) e Regras de Negócio (RdN) sejam respeitados.

### 1. Validação de Cenários de Sucesso
Este script é aplicado em requisições de criação de transações (Ganhos e Gastos) com dados válidos. Ele valida o Status Code e se o valor salvo é positivo (conforme RdN 1).

```javascript
// Teste de Status Code 201 (Created)
pm.test("Status code deve ser 201", function () {
    pm.response.to.have.status(201);
});

// Validação da integridade dos dados retornados
pm.test("Validar se o valor salvo é positivo e maior que zero", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData.valor).to.be.above(0);
});