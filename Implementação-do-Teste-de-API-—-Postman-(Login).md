# Implementação do Teste de API — Postman (Login)

## Coleção: NeyFinance API Tests
## Pasta: Login
## Endpoint testado: POST /api/login

Os scripts abaixo devem ser inseridos na aba **"Scripts" (Post-response)** de cada requisição no Postman.

Arquivo da coleção exportada: `postman/NeyFinance_Login.postman_collection.json` (referenciar o caminho real no repositório do grupo)

---

## CT01 — Login válido

**Método:** POST
**URL:** `{{base_url}}/api/login`

**Body (raw JSON):**
```json
{
  "email": "joao@email.com",
  "senha": "12345678"
}
```

**Script de teste (Post-response):**
```javascript
pm.test("CT01 - Status code é 200", function () {
    pm.response.to.have.status(200);
});

pm.test("CT01 - Retorna token de acesso", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData.token).to.not.be.empty;
});

pm.test("CT01 - Mensagem de sucesso", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData.message).to.eql("Login realizado com sucesso");
});
```

---

## CT02 — Email não preenchido

**Método:** POST
**URL:** `{{base_url}}/api/login`

**Body (raw JSON):**
```json
{
  "email": "",
  "senha": "12345678"
}
```

**Script de teste (Post-response):**
```javascript
pm.test("CT02 - Status code é 400", function () {
    pm.response.to.have.status(400);
});

pm.test("CT02 - Mensagem de email obrigatório", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData.message).to.eql("Email é obrigatório");
});
```

---

## CT03 — Email com formato inválido

**Método:** POST
**URL:** `{{base_url}}/api/login`

**Body (raw JSON):**
```json
{
  "email": "joaoemail.com",
  "senha": "12345678"
}
```

**Script de teste (Post-response):**
```javascript
pm.test("CT03 - Status code é 400", function () {
    pm.response.to.have.status(400);
});

pm.test("CT03 - Mensagem de email inválido", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData.message).to.eql("Email inválido");
});
```

---

## CT04 — Senha não preenchida

**Método:** POST
**URL:** `{{base_url}}/api/login`

**Body (raw JSON):**
```json
{
  "email": "joao@email.com",
  "senha": ""
}
```

**Script de teste (Post-response):**
```javascript
pm.test("CT04 - Status code é 400", function () {
    pm.response.to.have.status(400);
});

pm.test("CT04 - Mensagem de senha obrigatória", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData.message).to.eql("Senha é obrigatória");
});
```

---

## CT05 — Credenciais inválidas

**Método:** POST
**URL:** `{{base_url}}/api/login`

**Body (raw JSON):**
```json
{
  "email": "joao@email.com",
  "senha": "senhaerrada"
}
```

**Script de teste (Post-response):**
```javascript
pm.test("CT05 - Status code é 401", function () {
    pm.response.to.have.status(401);
});

pm.test("CT05 - Mensagem de credenciais inválidas", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData.message).to.eql("Credenciais inválidas");
});
```

---

## Variáveis de Ambiente (Postman)

| Variável | Valor |
|---|---|
| base_url | http://localhost:3000 |

## Como executar

1. Importar a coleção `NeyFinance_Login.postman_collection.json` no Postman
2. Selecionar o Environment com a variável `base_url`
3. Executar a pasta "Login" via Collection Runner
4. Exportar o relatório de execução (Run Results)