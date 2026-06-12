# Implementação do Teste de API no Postman – Validação de Contrato

## Objetivo

Validar se a estrutura da resposta do endpoint segue o contrato esperado pela aplicação.

---

## Endpoint Testado

```http
GET /api/usuarios/1
```

---

## Requisição

```http
GET {{baseUrl}}/api/usuarios/1
```

---

## Testes Implementados no Postman

```javascript
pm.test("Status Code deve ser 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Resposta deve ser JSON", function () {
    pm.response.to.be.json;
});

const response = pm.response.json();

pm.test("Campo id deve existir", function () {
    pm.expect(response).to.have.property("id");
});

pm.test("Campo nome deve existir", function () {
    pm.expect(response).to.have.property("nome");
});

pm.test("Campo email deve existir", function () {
    pm.expect(response).to.have.property("email");
});

pm.test("Email deve conter @", function () {
    pm.expect(response.email).to.include("@");
});
```

---

## Arquivo da Collection

```text
postman/usuarios-contrato.postman_collection.json
```

---

## Técnica Aplicada

### Validação de Contrato

O objetivo é garantir que a API mantenha a estrutura esperada da resposta, evitando que alterações futuras quebrem integrações com o frontend ou outros consumidores da API.

---

## Resultado Esperado

- Status HTTP 200.
- Resposta em JSON.
- Campos obrigatórios presentes.
- Dados retornados no formato esperado.