# Modelagem de Teste de API – Particionamento de Equivalência

## Objetivo

Validar o endpoint de autenticação da API do projeto utilizando a técnica de **Particionamento de Equivalência**, verificando o comportamento para diferentes categorias de dados de entrada.

---

## Técnica Utilizada

### Particionamento de Equivalência

A técnica divide os dados de entrada em grupos (partições) que devem produzir o mesmo comportamento. Assim, testa-se um representante de cada grupo, reduzindo a quantidade de casos necessários.

---

## Endpoint Testado

```http
POST /api/login
```

---

## Requisição Esperada

```json
{
  "email": "usuario@email.com",
  "senha": "123456"
}
```

---

## Classes de Equivalência

| Classe | Exemplo | Válida |
|----------|----------|----------|
| Usuário válido e senha válida | usuario@email.com / 123456 | Sim |
| Usuário válido e senha inválida | usuario@email.com / 000000 | Não |
| Usuário inexistente | inexistente@email.com | Não |
| E-mail em formato inválido | usuarioemail.com | Não |
| Campos vazios | "" | Não |

---

## Casos de Teste

### CT01 – Credenciais válidas

**Entrada**

```json
{
  "email": "usuario@email.com",
  "senha": "123456"
}
```

**Resultado Esperado**

```http
200 OK
```

---

### CT02 – Senha inválida

**Entrada**

```json
{
  "email": "usuario@email.com",
  "senha": "000000"
}
```

**Resultado Esperado**

```http
401 Unauthorized
```

---

### CT03 – Usuário inexistente

**Entrada**

```json
{
  "email": "inexistente@email.com",
  "senha": "123456"
}
```

**Resultado Esperado**

```http
404 Not Found
```

---

### CT04 – E-mail inválido

**Entrada**

```json
{
  "email": "usuarioemail.com",
  "senha": "123456"
}
```

**Resultado Esperado**

```http
400 Bad Request
```

---

### CT05 – Campos vazios

**Entrada**

```json
{
  "email": "",
  "senha": ""
}
```

**Resultado Esperado**

```http
400 Bad Request
```

---

## Critérios de Aceitação

- O sistema deve autenticar apenas usuários válidos.
- O sistema deve rejeitar credenciais incorretas.
- O sistema deve validar o formato do e-mail.
- O sistema deve impedir requisições com campos vazios.

---

## Resultado Esperado

O endpoint deve responder corretamente para cada classe de equivalência definida, garantindo a confiabilidade do processo de autenticação.