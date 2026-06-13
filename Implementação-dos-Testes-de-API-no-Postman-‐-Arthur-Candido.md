# Implementação dos Testes de API no Postman

## Objetivo

Implementar no Postman os casos de teste definidos na modelagem do endpoint de login da API do NeyFinance.

## Endpoint Testado

POST /api/auth/login

## Collection Utilizada

Arquivo da Collection:

`postman/NeyFinance_Login_Tests.postman_collection.json`

## Casos de Teste Implementados

| ID | Cenário |
|----|----------|
| CT01 | Login com credenciais válidas |
| CT02 | E-mail com formato inválido |
| CT03 | E-mail não cadastrado |
| CT04 | E-mail vazio |
| CT05 | Senha incorreta |
| CT06 | Senha vazia |

## Exemplo de Script de Teste

```javascript
pm.test("Status code é 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Token retornado", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData.token).to.exist;
});
```

## Exemplo de Script para Falha de Autenticação

```javascript
pm.test("Status code é 401", function () {
    pm.response.to.have.status(401);
});

pm.test("Mensagem de erro presente", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData.message).to.exist;
});
```

## Arquivos Relacionados

- Collection Postman: `postman/NeyFinance_Login_Tests.postman_collection.json`
- Ambiente Postman: `postman/NeyFinance.postman_environment.json`

## Evidências

Os testes foram executados utilizando o Collection Runner do Postman e os resultados encontram-se documentados na página de relatório de execução.