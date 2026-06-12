# Documentação do Endpoint - Login

## Endpoint

**POST** `/usuarios/login`

## Objetivo

Realizar a autenticação do usuário e retornar um token JWT para acesso aos endpoints protegidos da API.

## URL

```
http://localhost:8080/usuarios/login
```

## Cabeçalhos

| Cabeçalho | Valor |
|------------|--------|
| Content-Type | application/json |

## Corpo da Requisição

```json
{
  "login": "joao@teste.com",
  "senha": "123456"
}
```

## Resposta de Sucesso

**Status Code:** 200

```json
{
  "token": "eyJhbGciOiJIUzI1NiJ9..."
}
```

## Resposta de Erro

### Credenciais inválidas

**Status Code:** 401

```json
{
  "mensagem": "Usuário ou senha inválidos"
}
```

## Regras de Negócio

- O login deve estar cadastrado no sistema.
- A senha deve corresponder ao usuário informado.
- Em caso de sucesso, a API retorna um token JWT.
- O token deve ser utilizado nos endpoints protegidos.

## Testes Relacionados

- CT01 – Login válido
- CT02 – Login sem usuário
- CT03 – Login sem senha
- CT04 – Login com credenciais inválidas