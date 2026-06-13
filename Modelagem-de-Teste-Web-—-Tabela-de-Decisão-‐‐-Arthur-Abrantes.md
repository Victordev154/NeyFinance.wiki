# Modelagem de Teste Web — Tabela de Decisão

## Interface
Tela de Login (campos: usuário/email, senha, botão "Entrar")

## Tabela de Decisão

| Condição / Regra | CT06 | CT07 | CT08 | CT09 |
|---|---|---|---|---|
| R1 — Usuário cadastrado | S | N | S | N |
| R2 — Senha correta | S | S | N | N |
| Resultado esperado | Login realizado | Usuário não encontrado | Senha inválida | Usuário ou senha inválidos |

## Casos de Teste Derivados da Tabela de Decisão

### CT06 — Validação da Regra R1 e R2

| Campo | Valor |
|---|---|
| Email | joao@email.com |
| Senha | 12345678 |

**Resultado esperado:** Login realizado com sucesso.

---

### CT07 — Validação da Regra R1

| Campo | Valor |
|---|---|
| Email | naoexiste@email.com |
| Senha | 12345678 |

**Resultado esperado:** Usuário não encontrado.

---

### CT08 — Validação da Regra R2

| Campo | Valor |
|---|---|
| Email | joao@email.com |
| Senha | senhaerrada |

**Resultado esperado:** Senha inválida.

---

### CT09 — Validação das Regras R1 e R2

| Campo | Valor |
|---|---|
| Email | (vazio) |
| Senha | (vazio) |

**Resultado esperado:** Usuário ou senha inválidos.