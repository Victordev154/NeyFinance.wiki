# Documentação do Endpoint - Cadastro de Usuário

## Endpoint

POST /usuarios

## Objetivo

Cadastrar um novo usuário no sistema NeyFinance.

## URL

```
http://localhost:8080/usuarios
```

## Headers

| Header | Valor |
|----------|----------|
| Content-Type | application/json |

## Corpo da Requisição

```json
{
  "nome": "João Silva",
  "email": "joao@teste.com",
  "senha": "123456"
}
```

## Resposta de Sucesso

Status: 201 Created

```json
{
  "id": 1,
  "nome": "João Silva",
  "email": "joao@teste.com"
}
```

## Possíveis Erros

### Email já cadastrado

Status: 400

```json
{
  "erro": "Email já cadastrado"
}
```

### Dados inválidos

Status: 400

```json
{
  "erro": "Dados inválidos"
}
```

## Regras de Negócio

- Nome é obrigatório.
- Email deve possuir formato válido.
- Senha deve possuir no mínimo 6 caracteres.
- Não é permitido email duplicado.

## Casos de Teste Relacionados

- CT01 – Cadastro válido
- CT02 – Nome vazio
- CT03 – Email inválido
- CT04 – Senha curta