# Documentação do Endpoint de Login

## Endpoint

```http
POST /api/login
```

---

## Objetivo

Realizar a autenticação de usuários cadastrados no sistema.

---

## URL

```http
https://api.seuprojeto.com/api/login
```

> Substituir pela URL real da API.

---

## Método HTTP

```http
POST
```

---

## Headers

| Header | Valor |
|----------|----------|
| Content-Type | application/json |

---

## Corpo da Requisição

```json
{
  "email": "usuario@email.com",
  "senha": "123456"
}
```

---

## Resposta de Sucesso

**Status Code**

```http
200 OK
```

**Exemplo**

```json
{
  "token": "jwt-token",
  "usuario": {
    "id": 1,
    "nome": "Usuário Teste"
  }
}
```

---

## Resposta de Falha

### Credenciais Inválidas

```http
401 Unauthorized
```

```json
{
  "erro": "Usuário ou senha inválidos"
}
```

### Requisição Inválida

```http
400 Bad Request
```

```json
{
  "erro": "Dados obrigatórios não informados"
}
```

---

## Parâmetros

| Campo | Tipo | Obrigatório |
|---------|---------|---------|
| email | string | Sim |
| senha | string | Sim |

---

## Observações

- O e-mail deve estar cadastrado.
- A senha deve corresponder ao usuário informado.
- O endpoint retorna um token de autenticação em caso de sucesso.