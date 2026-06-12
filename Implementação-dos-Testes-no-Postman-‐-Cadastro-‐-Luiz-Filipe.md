# Implementação dos Testes no Postman — Cadastro de Usuário

## Endpoint
POST http://localhost:8080/usuarios

## Configuração da Requisição

### Headers
| Key | Value |
|---|---|
| Content-Type | application/json |

### Autenticação
Não requerida.

---

## Caso de Teste CT01 — Cadastro com dados válidos

### Body (Request)
```json
{
  "nome": "Luiz Filipe",
  "login": "luizfilipe@email.com",
  "senha": "123456"
}
```

### Testes (Postman - Tests)
```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Retorna id do usuário cadastrado", function () {
    var json = pm.response.json();
    pm.expect(json.id).to.be.a('number');
});

pm.test("Retorna nome do usuário cadastrado", function () {
    var json = pm.response.json();
    pm.expect(json.nome).to.eql("Luiz Filipe");
});
```

---

## Caso de Teste CT02 — Nome vazio

### Body (Request)
```json
{
  "nome": "",
  "login": "luizfilipe@email.com",
  "senha": "123456"
}
```

### Testes (Postman - Tests)
```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});
```

---

## Caso de Teste CT03 — Login inválido (sem @)

### Body (Request)
```json
{
  "nome": "Luiz Filipe",
  "login": "luizfilipeemail.com",
  "senha": "123456"
}
```

### Testes (Postman - Tests)
```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});
```

---

## Caso de Teste CT04 — Senha vazia

### Body (Request)
```json
{
  "nome": "Luiz Filipe",
  "login": "luizfilipe@email.com",
  "senha": ""
}
```

### Testes (Postman - Tests)
```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});
```

---

## Passo a Passo de Execução no Postman

1. Abra o Postman
2. Crie uma nova requisição clicando em **New → HTTP Request**
3. Selecione o método **POST**
4. Digite a URL: `http://localhost:8080/usuarios`
5. Vá na aba **Headers** e adicione `Content-Type: application/json`
6. Vá na aba **Body**, selecione **raw** e mude para **JSON**
7. Cole o body do caso de teste desejado
8. Vá na aba **Tests** e cole o script de teste
9. Clique em **Send**
10. Verifique os resultados na aba **Test Results**