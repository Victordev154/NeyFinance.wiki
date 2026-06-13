# Documentação do Endpoint — Cadastro

## Endpoint
**POST** `/api/cadastro`

## Descrição
Cadastra um novo usuário no sistema, validando os dados informados (nome, email, senha e confirmação de senha).

## URL Base
http://localhost:3000/
## Headers da Requisição

| Header | Valor |
|---|---|
| Content-Type | application/json |

## Parâmetros do Corpo (Body)

| Campo | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| nome | string | Sim | Nome completo do usuário |
| email | string | Sim | Email válido e único |
| senha | string | Sim | Senha com no mínimo 8 caracteres |
| confirmarSenha | string | Sim | Deve ser igual ao campo senha |

## Exemplo de Requisição

```json
POST /api/cadastro
Content-Type: application/json

{
  "nome": "João Silva",
  "email": "joao@email.com",
  "senha": "12345678",
  "confirmarSenha": "12345678"
}
```

## Respostas

### Sucesso — 201 Created

```json
{
  "message": "Cadastro realizado com sucesso"
}
```

### Erro — 400 Bad Request (nome não preenchido)

```json
{
  "message": "Nome obrigatório"
}
```

### Erro — 400 Bad Request (email inválido)

```json
{
  "message": "Email inválido"
}
```

### Erro — 400 Bad Request (senha inválida)

```json
{
  "message": "Senha inválida"
}
```

### Erro — 400 Bad Request (senhas diferentes)

```json
{
  "message": "Senhas diferentes"
}
```

## Tabela de Status Codes

| Status Code | Significado |
|---|---|
| 201 | Cadastro realizado com sucesso |
| 400 | Erro de validação nos dados enviados |