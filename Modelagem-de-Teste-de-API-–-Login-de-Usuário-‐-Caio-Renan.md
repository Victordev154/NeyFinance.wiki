# Modelagem de Teste de API – Login de Usuário

## Técnica Utilizada

Tabela de Decisão

## Endpoint Testado

**POST** `/usuarios/login`

### Objetivo

Validar as regras de autenticação da API de login do sistema NeyFinance.

## Tabela de Decisão

| Condição / Regra | CT01 | CT02 | CT03 | CT04 |
|------------------|------|------|------|------|
| Login informado | S | N | S | S |
| Senha informada | S | S | N | S |
| Credenciais válidas | S | N | N | N |
| Resultado esperado | Token JWT gerado | Erro de validação | Erro de validação | Acesso negado |

## Casos de Teste

### CT01 - Login válido

**Request**

```json
{
  "login": "joao@teste.com",
  "senha": "123456"
}
```

**Resultado Esperado**

- Status Code: 200
- Retorno contendo token JWT

### CT02 - Login não informado

**Request**

```json
{
  "login": "",
  "senha": "123456"
}
```

**Resultado Esperado**

- Status Code: 400 ou 403
- Mensagem de erro informando login obrigatório

### CT03 - Senha não informada

**Request**

```json
{
  "login": "joao@teste.com",
  "senha": ""
}
```

**Resultado Esperado**

- Status Code: 400 ou 403
- Mensagem de erro informando senha obrigatória

### CT04 - Credenciais inválidas

**Request**

```json
{
  "login": "joao@teste.com",
  "senha": "senhaErrada"
}
```

**Resultado Esperado**

- Status Code: 401 ou 403
- Mensagem de acesso negado