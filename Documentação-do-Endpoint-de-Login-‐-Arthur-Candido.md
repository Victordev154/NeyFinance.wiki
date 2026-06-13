# Documentação do Endpoint de Login

## Endpoint

POST /api/auth/login

## Descrição

Realiza a autenticação de um usuário no sistema NeyFinance.

## Requisição

### Headers

| Nome | Valor |
|--------|--------|
| Content-Type | application/json |

### Body

```json
{
  "email": "usuario@email.com",
  "password": "123456"
}