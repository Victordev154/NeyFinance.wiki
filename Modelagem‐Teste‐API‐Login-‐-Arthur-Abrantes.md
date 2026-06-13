# Modelagem de Teste de API — Tabela de Decisão

## Endpoint
**POST** `/api/login`

## Descrição
Endpoint responsável por autenticar um usuário a partir de email e senha, retornando um token de acesso em caso de sucesso.

## Payload de Requisição (exemplo)

```json
{
  "email": "joao@email.com",
  "senha": "12345678"
}
```

## Tabela de Decisão

| Condição / Regra | CT01 | CT02 | CT03 | CT04 | CT05 |
|---|---|---|---|---|---|
| R1 — Email preenchido | S | N | S | S | S |
| R2 — Email com formato válido | S | S | N | S | S |
| R3 — Senha preenchida | S | S | S | N | S |
| R4 — Credenciais corretas (existem na base) | S | S | S | S | N |
| Status Code esperado | 200 | 400 | 400 | 400 | 401 |
| Resultado esperado | Login realizado, token retornado | Email obrigatório | Email inválido | Senha obrigatória | Credenciais inválidas |

## Casos de Teste Derivados da Tabela de Decisão

### CT01 — Validação da Regra R1, R2, R3 e R4 (login válido)

| Campo | Valor |
|---|---|
| email | joao@email.com |
| senha | 12345678 |

**Resultado esperado:**
- Status Code: `200 OK`
- Corpo da resposta contém campo `token` (não vazio)
- Corpo da resposta contém `"message": "Login realizado com sucesso"`

---

### CT02 — Validação da Regra R1 (email não preenchido)

| Campo | Valor |
|---|---|
| email | (vazio) |
| senha | 12345678 |

**Resultado esperado:**
- Status Code: `400 Bad Request`
- Corpo da resposta contém `"message": "Email é obrigatório"`

---

### CT03 — Validação da Regra R2 (email com formato inválido)

| Campo | Valor |
|---|---|
| email | joaoemail.com |
| senha | 12345678 |

**Resultado esperado:**
- Status Code: `400 Bad Request`
- Corpo da resposta contém `"message": "Email inválido"`

---

### CT04 — Validação da Regra R3 (senha não preenchida)

| Campo | Valor |
|---|---|
| email | joao@email.com |
| senha | (vazio) |

**Resultado esperado:**
- Status Code: `400 Bad Request`
- Corpo da resposta contém `"message": "Senha é obrigatória"`

---

### CT05 — Validação da Regra R4 (credenciais inválidas)

| Campo | Valor |
|---|---|
| email | joao@email.com |
| senha | senhaerrada |

**Resultado esperado:**
- Status Code: `401 Unauthorized`
- Corpo da resposta contém `"message": "Credenciais inválidas"`

---

## Resumo dos Casos de Teste

| Caso de Teste | Status Code Esperado | Resultado Esperado |
|---|---|---|
| CT01 | 200 | Login realizado com sucesso (token retornado) |
| CT02 | 400 | Email é obrigatório |
| CT03 | 400 | Email inválido |
| CT04 | 400 | Senha é obrigatória |
| CT05 | 401 | Credenciais inválidas |