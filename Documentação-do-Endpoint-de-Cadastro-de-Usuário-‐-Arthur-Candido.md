# Documentação do Endpoint de Cadastro de Usuário

## Informações Gerais

| Campo | Valor |
|---------|---------|
| Nome | Cadastro de Usuário |
| Método HTTP | POST |
| Endpoint | /api/users/register |
| Autenticação | Não requerida |

---

## Descrição

Este endpoint permite o cadastro de novos usuários no sistema NeyFinance.

Após o envio dos dados válidos, o usuário é registrado na base de dados e fica apto a utilizar as funcionalidades do sistema.

---

## Requisição

### Headers

| Nome | Valor |
|--------|--------|
| Content-Type | application/json |

### Body

```json
{
  "name": "João Silva",
  "email": "joao@email.com",
  "password": "Senha@123"
}
```

---

## Campos da Requisição

| Campo | Tipo | Obrigatório | Descrição |
|---------|---------|---------|---------|
| name | String | Sim | Nome completo do usuário |
| email | String | Sim | E-mail válido e único |
| password | String | Sim | Senha com no mínimo 8 caracteres |

---

## Respostas

### 201 - Created

```json
{
  "message": "Usuário cadastrado com sucesso"
}
```

Descrição:
- Usuário criado corretamente.

---

### 400 - Bad Request

```json
{
  "message": "Dados inválidos"
}
```

Descrição:
- Campos obrigatórios ausentes.
- E-mail em formato inválido.
- Senha fora dos requisitos mínimos.

---

### 409 - Conflict

```json
{
  "message": "Usuário já cadastrado"
}
```

Descrição:
- O e-mail informado já existe na base de dados.

---

## Regras de Negócio

- O e-mail deve possuir formato válido.
- O e-mail não pode estar previamente cadastrado.
- A senha deve possuir no mínimo 8 caracteres.
- Todos os campos são obrigatórios.

---

## Exemplos de Uso

### Cadastro Válido

```json
{
  "name": "Maria Souza",
  "email": "maria@email.com",
  "password": "Senha@123"
}
```

Resultado esperado: **201 Created**

### Cadastro com E-mail Já Existente

```json
{
  "name": "Maria Souza",
  "email": "usuario_existente@email.com",
  "password": "Senha@123"
}
```

Resultado esperado: **409 Conflict**