# Modelagem de Teste de API — Tabela de Decisão

## Endpoint
**POST** `/api/cadastro`

## Descrição
Endpoint responsável por cadastrar um novo usuário no sistema, validando nome, email, senha e confirmação de senha.

## Payload de Requisição (exemplo)

```json
{
  "nome": "João Silva",
  "email": "joao@email.com",
  "senha": "12345678",
  "confirmarSenha": "12345678"
}
```

## Tabela de Decisão

| Condição / Regra | CT01 | CT02 | CT03 | CT04 | CT05 |
|---|---|---|---|---|---|
| R1 — Nome preenchido | S | N | S | S | S |
| R2 — Email válido | S | S | N | S | S |
| R3 — Senha >= 8 caracteres | S | S | S | N | S |
| R4 — Confirmação igual à senha | S | S | S | S | N |
| Status Code esperado | 201 | 400 | 400 | 400 | 400 |
| Resultado esperado | Cadastro realizado | Nome obrigatório | Email inválido | Senha inválida | Senhas diferentes |

## Casos de Teste Derivados da Tabela de Decisão

### CT01 — Validação da Regra R1

| Campo | Valor |
|---|---|
| nome | João Silva |
| email | joao@email.com |
| senha | 12345678 |
| confirmarSenha | 12345678 |

**Resultado esperado:**
- Status Code: `201 Created`
- Corpo da resposta contém `"message": "Cadastro realizado com sucesso"`

---

### CT02 — Validação da Regra R1

| Campo | Valor |
|---|---|
|