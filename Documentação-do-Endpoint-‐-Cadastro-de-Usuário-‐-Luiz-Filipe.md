# Documentação do Endpoint — Cadastro de Usuário

## Endpoint
POST /usuarios

## Descrição
Responsável pelo cadastro de novos usuários no sistema NeyFinance.

## Requisição

### Headers
| Key | Value |
|---|---|
| Content-Type | application/json |

### Autenticação
Não requerida.

### Body
```json
{
  "nome": "string",
  "login": "string",
  "senha": "string"
}
```

## Respostas

### 200 — Cadastro realizado com sucesso
```json
{
  "id": 1,
  "nome": "Luiz Filipe"
}
```

### 400 — Nome vazio
```json
{
  "timestamp": "2026-06-12T10:15:30Z",
  "status": 400,
  "error": "Bad Request",
  "message": "Nome é obrigatório"
}
```

### 400 — Login inválido
```json
{
  "timestamp": "2026-06-12T10:15:30Z",
  "status": 400,
  "error": "Bad Request",
  "message": "Login é obrigatório"
}
```

### 400 — Senha vazia
```json
{
  "timestamp": "2026-06-12T10:15:30Z",
  "status": 400,
  "error": "Bad Request",
  "message": "Senha é obrigatória"
}
```

### 500 — Login já cadastrado
```json
{
  "timestamp": "2026-06-12T10:15:30Z",
  "status": 500,
  "error": "Internal Server Error",
  "message": "could not execute statement [Duplicate entry]"
}
```

## Exemplo de Requisição