# Endpoint POST /auth/login

## Objetivo

Realizar a autenticação do usuário no sistema NeyFinance.

---

## URL

```
POST /auth/login
```

---

## Descrição

Este endpoint permite que um usuário autenticado obtenha acesso ao sistema através de suas credenciais.

---

## Parâmetros da Requisição

### Body (JSON)

```json
{
  "email": "usuario@email.com",
  "senha": "123456"
}
```

| Campo | Tipo | Obrigatório | Descrição |
|---------|---------|---------|---------|
| email | String | Sim | E-mail do usuário |
| senha | String | Sim | Senha do usuário |

---

## Exemplo de Requisição

```http
POST /auth/login HTTP/1.1
Content-Type: application/json

{
  "email": "caio@email.com",
  "senha": "senha123"
}
```

---

## Resposta de Sucesso

### Status 200

```json
{
  "token": "jwt_token_exemplo"
}
```

---

## Possíveis Erros

### Status 400

```json
{
  "message": "Dados inválidos"
}
```

### Status 401

```json
{
  "message": "Credenciais inválidas"
}
```

---

## Casos de Teste Relacionados

| ID | Cenário |
|----|----------|
| CT001 | Login com credenciais válidas |
| CT002 | Login com senha incorreta |
| CT003 | Login sem informar senha |

---

## Resultado Esperado

O sistema deve permitir acesso apenas para usuários com credenciais válidas e retornar mensagens adequadas em caso de erro.