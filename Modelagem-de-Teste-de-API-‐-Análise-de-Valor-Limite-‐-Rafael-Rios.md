# Documentação do Endpoint POST /usuarios

## Objetivo

Realizar o cadastro de novos usuários no sistema NeyFinance.

---

## Endpoint

```http
POST /usuarios
```

---

## Descrição

Este endpoint recebe os dados de um usuário e realiza seu cadastro no sistema.

---

## Cabeçalhos

| Cabeçalho | Valor |
|------------|--------|
| Content-Type | application/json |

---

## Body da Requisição

```json
{
  "nome": "Usuário Teste",
  "email": "teste@neyfinance.com",
  "senha": "123456"
}
```

---

## Parâmetros

| Campo | Tipo | Obrigatório | Descrição |
|---------|---------|---------|---------|
| nome | String | Sim | Nome do usuário |
| email | String | Sim | E-mail do usuário |
| senha | String | Sim | Senha de acesso |

---

## Resposta de Sucesso

### Status 201

```json
{
  "id": 1,
  "nome": "Usuário Teste",
  "email": "teste@neyfinance.com"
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

### Status 409 - Usuário Já Cadastrado

```json
{
  "message": "E-mail já cadastrado"
}
```

---

## Casos de Teste Relacionados

| ID | Cenário |
|----|----------|
| CT001 | Cadastro com dados válidos |
| CT002 | Senha com 5 caracteres |
| CT003 | Senha com 6 caracteres |
| CT004 | Senha com 20 caracteres |
| CT005 | Senha com 21 caracteres |
| CT006 | E-mail já cadastrado |

---

## Regras de Negócio

- Nome é obrigatório.
- E-mail deve ser único.
- Senha deve possuir entre 6 e 20 caracteres.
- Todos os campos obrigatórios devem ser informados.

---

## Resultado Esperado

O endpoint deve permitir o cadastro apenas quando todos os dados estiverem de acordo com as regras de negócio do sistema.