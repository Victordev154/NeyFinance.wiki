# Documentação do Endpoint – Cadastro de Usuários

## Endpoint

```http
POST /api/usuarios
```

---

## Objetivo

Cadastrar um novo usuário no sistema.

---

## Método HTTP

```http
POST
```

---

## Headers

| Header | Valor |
|----------|----------|
| Content-Type | application/json |

---

## Corpo da Requisição

```json
{
  "nome": "João Silva",
  "email": "joao@email.com",
  "senha": "123456"
}
```

---

## Parâmetros

| Campo | Tipo | Obrigatório | Regra |
|---------|---------|---------|---------|
| nome | string | Sim | Entre 3 e 100 caracteres |
| email | string | Sim | Formato válido |
| senha | string | Sim | Mínimo de 6 caracteres |

---

## Resposta de Sucesso

```http
201 Created
```

```json
{
  "id": 1,
  "nome": "João Silva",
  "email": "joao@email.com"
}
```

---

## Respostas de Erro

### Nome abaixo do limite

```http
400 Bad Request
```

```json
{
  "erro": "Nome deve possuir no mínimo 3 caracteres"
}
```

### Nome acima do limite

```http
400 Bad Request
```

```json
{
  "erro": "Nome deve possuir no máximo 100 caracteres"
}
```

### Email inválido

```http
400 Bad Request
```

```json
{
  "erro": "Email inválido"
}
```

### Usuário já cadastrado

```http
409 Conflict
```

```json
{
  "erro": "Usuário já existe"
}
```

---

## Regras de Negócio

1. O nome deve possuir entre 3 e 100 caracteres.
2. O e-mail deve ser único.
3. O e-mail deve possuir formato válido.
4. A senha deve possuir pelo menos 6 caracteres.

---

## Endpoint Utilizado no Teste

Este endpoint foi utilizado na modelagem de teste baseada na técnica de **Análise de Valor Limite**, validando os limites mínimo e máximo do campo nome.