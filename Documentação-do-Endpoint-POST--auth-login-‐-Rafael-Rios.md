# Documentação do Endpoint POST /auth/login

## Objetivo

Realizar a autenticação de usuários no sistema NeyFinance.

---

## Endpoint

```http
POST /auth/login
```

---

## Descrição

Este endpoint recebe as credenciais do usuário e retorna um token de autenticação caso os dados informados sejam válidos.

---

## Cabeçalhos

| Cabeçalho | Valor |
|------------|--------|
| Content-Type | application/json |

---

## Parâmetros da Requisição

### Body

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
  "email": "usuario@email.com",
  "senha": "123456"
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

### Status 400 - Dados Inválidos

```json
{
  "message": "Dados inválidos"
}
```

### Status 401 - Credenciais Inválidas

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
| CT003 | Login sem senha |
| CT004 | Login sem e-mail |
| CT005 | E-mail em formato inválido |

---

## Regras de Negócio

- O usuário deve possuir cadastro ativo.
- O e-mail deve estar em formato válido.
- A senha deve ser informada.
- Apenas credenciais válidas devem gerar token de acesso.

---

## Resultado Esperado

O endpoint deve autenticar usuários válidos e rejeitar tentativas de acesso com credenciais inválidas.