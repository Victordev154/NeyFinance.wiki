# Modelagem de Teste Web — Tabela de Decisão

## Interface
Tela de Cadastro de Usuário (campos: nome, email, senha, confirmar senha, botão "Cadastrar")

## Tabela de Decisão

| Condição / Regra | CT01 | CT02 | CT03 | CT04 | CT05 |
|---|---|---|---|---|---|
| R1 — Nome preenchido | S | N | S | S | S |
| R2 — Email válido | S | S | N | S | S |
| R3 — Senha >= 8 caracteres | S | S | S | N | S |
| R4 — Confirmação igual à senha | S | S | S | S | N |
| Resultado esperado | Cadastro realizado | Nome obrigatório | Email inválido | Senha inválida | Senhas diferentes |

## Casos de Teste Derivados da Tabela de Decisão

### CT01 — Validação da Regra R1

| Campo | Valor |
|---|---|
| Nome | João Silva |
| Email | joao@email.com |
| Senha | 12345678 |
| Confirmar Senha | 12345678 |

**Resultado esperado:** Cadastro realizado com sucesso.

---

### CT02 — Validação da Regra R1

| Campo | Valor |
|---|---|
| Nome | (vazio) |
| Email | joao@email.com |
| Senha | 12345678 |
| Confirmar Senha | 12345678 |

**Resultado esperado:** Nome obrigatório.

---

### CT03 — Validação da Regra R2

| Campo | Valor |
|---|---|
| Nome | João Silva |
| Email | joaoemail.com |
| Senha | 12345678 |
| Confirmar Senha | 12345678 |

**Resultado esperado:** Email inválido.

---

### CT04 — Validação da Regra R3

| Campo | Valor |
|---|---|
| Nome | João Silva |
| Email | joao@email.com |
| Senha | 123 |
| Confirmar Senha | 123 |

**Resultado esperado:** Senha inválida.

---

### CT05 — Validação da Regra R4

| Campo | Valor |
|---|---|
| Nome | João Silva |
| Email | joao@email.com |
| Senha | 12345678 |
| Confirmar Senha | 87654321 |

**Resultado esperado:** Senhas diferentes.