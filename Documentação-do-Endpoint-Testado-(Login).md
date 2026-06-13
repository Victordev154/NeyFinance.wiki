# Documentação do Endpoint — Login

## Endpoint
**POST** `/api/login`

## Descrição
Autentica um usuário no sistema a partir de email e senha. Em caso de sucesso, retorna um token JWT para uso nas demais requisições autenticadas.

## URL Base
http://localhost:3000/
## Headers da Requisição

| Header | Valor |
|---|---|
| Content-Type | application/json |

## Parâmetros do Corpo (Body)

| Campo | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| email | string | Sim | Email cadastrado do usuário |
| senha | string | Sim | Senha do usuário (mínimo 8 caracteres) |

## Exemplo de Requisição

```json
POST /api/login
Content-Type: application/json

{
  "email": "joao@email.com",
  "senha": "12345678"
}
```

## Respostas

### Sucesso — 200 OK

```json
{
  "message": "Login realizado com sucesso",
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

### Erro — 400 Bad Request (email não preenchido)

```json
{
  "message": "Email é obrigatório"
}
```

### Erro — 400 Bad Request (email inválido)

```json
{
  "message": "Email inválido"
}
```

### Erro — 400 Bad Request (senha não preenchida)

```json
{
  "message": "Senha é obrigatória"
}
```

### Erro — 401 Unauthorized (credenciais inválidas)

```json
{
  "message": "Credenciais inválidas"
}
```

## Tabela de Status Codes

| Status Code | Significado |
|---|---|
| 200 | Login realizado com sucesso |
| 400 | Erro de validação nos dados enviados |
| 401 | Email ou senha incorretos |