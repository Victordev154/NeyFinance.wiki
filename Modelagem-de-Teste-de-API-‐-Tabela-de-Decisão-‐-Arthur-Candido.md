# Modelagem de Teste de API - Tabela de Decisão

## Técnica Utilizada

Tabela de Decisão

## Objetivo

Validar o comportamento do endpoint de cadastro de usuário da API do NeyFinance considerando diferentes combinações de dados informados pelo cliente.

## Endpoint

POST /api/users/register

## Condições

| Condição | Descrição |
|-----------|-----------|
| C1 | Nome preenchido |
| C2 | E-mail válido |
| C3 | Senha atende aos requisitos mínimos |
| C4 | E-mail não cadastrado anteriormente |

## Ações

| Ação | Descrição |
|--------|-----------|
| A1 | Cadastro realizado com sucesso |
| A2 | Retornar erro de validação |
| A3 | Retornar erro de usuário já existente |

## Tabela de Decisão

| Condições/Ações | R1 | R2 | R3 | R4 | R5 |
|-----------------|----|----|----|----|----|
| Nome preenchido | S | S | S | N | S |
| E-mail válido | S | S | N | S | S |
| Senha válida | S | N | S | S | S |
| E-mail não cadastrado | S | S | S | S | N |
| Cadastro realizado | X | - | - | - | - |
| Erro de validação | - | X | X | X | - |
| Usuário já existente | - | - | - | - | X |

## Casos de Teste Derivados

### CT01 - Cadastro válido

**Entrada**

```json
{
  "name": "João Silva",
  "email": "joao@email.com",
  "password": "Senha@123"
}
```

**Resultado esperado:** 201 Created

---

### CT02 - Senha inválida

**Entrada**

```json
{
  "name": "João Silva",
  "email": "joao@email.com",
  "password": "123"
}
```

**Resultado esperado:** 400 Bad Request

---

### CT03 - E-mail inválido

**Entrada**

```json
{
  "name": "João Silva",
  "email": "email-invalido",
  "password": "Senha@123"
}
```

**Resultado esperado:** 400 Bad Request

---

### CT04 - Nome não informado

**Entrada**

```json
{
  "name": "",
  "email": "joao@email.com",
  "password": "Senha@123"
}
```

**Resultado esperado:** 400 Bad Request

---

### CT05 - Usuário já cadastrado

**Entrada**

```json
{
  "name": "João Silva",
  "email": "usuario_existente@email.com",
  "password": "Senha@123"
}
```

**Resultado esperado:** 409 Conflict