# Documentação do Endpoint — Delete de Usuário

## Endpoint
DELETE /usuarios/{id}

## Descrição
Responsável pela exclusão de um usuário cadastrado no sistema NeyFinance. Requer autenticação via token JWT.

## Requisição

### Headers
| Key | Value |
|---|---|
| Content-Type | application/json |
| Authorization | Bearer {token} |

### Parâmetros de URL
| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| id | Long | Sim | ID numérico do usuário a ser excluído |

### Body
Não requerido.

### Autenticação
Requerida. O token JWT deve ser obtido previamente através do endpoint `POST /usuarios/login`.

## Respostas

### 204 — Usuário excluído com sucesso
Sem corpo na resposta.

### 400 — ID inválido
```json
{
  "timestamp": "2026-06-12T10:15:30Z",
  "status": 400,
  "error": "Bad Request",
  "message": "ID inválido"
}
```

### 403 — Sem autenticação
```json
{
  "timestamp": "2026-06-12T10:15:30Z",
  "status": 403,
  "error": "Forbidden",
  "message": "Access Denied"
}
```

### 404 — Usuário não encontrado
```json
{
  "timestamp": "2026-06-12T10:15:30Z",
  "status": 404,
  "error": "Not Found",
  "message": "Usuário não encontrado"
}
```

## Exemplo de Requisição