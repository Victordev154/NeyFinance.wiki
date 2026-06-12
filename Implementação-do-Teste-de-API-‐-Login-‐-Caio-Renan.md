# Implementação do Teste de API no Postman

## Endpoint Testado

POST /usuarios/login

## Ferramenta Utilizada

- Postman
- JavaScript (Scripts de Teste do Postman)

## Configuração da Requisição

### URL

```
http://localhost:8080/usuarios/login
```

### Método

```
POST
```

### Body

```json
{
  "login": "joao@teste.com",
  "senha": "123456"
}
```

## Script de Teste

Arquivo:

`postman-test/login-tests.js`

### Casos Implementados

#### CT01 - Deve retornar status 200

```javascript
pm.test("Status code é 200", function () {
    pm.response.to.have.status(200);
});
```

#### CT02 - Deve retornar token JWT

```javascript
pm.test("Resposta contém token", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData.token).to.exist;
});
```

#### CT03 - Tempo de resposta aceitável

```javascript
pm.test("Tempo de resposta menor que 1000ms", function () {
    pm.expect(pm.response.responseTime).to.be.below(1000);
});
```

## Arquivo Referenciado

- `postman-test/login-tests.js`

## Execução

Os testes são executados automaticamente após a requisição ser enviada pelo Postman.