# Modelagem de Teste de Interface — Tabela de Decisão

## Tela Testada
Tela de Login — `login.html`

## Descrição
Validação do comportamento da tela de login do sistema NeyFinance para diferentes combinações de entrada nos campos e-mail e senha.

## Interface

A tela de login possui os seguintes elementos:
- Campo **E-mail** (id=f-email)
- Campo **Senha** (id=f-senha)
- Botão **Entrar** (type=submit)
- Área de **mensagem de erro** (id=alert-msg)

## Tabela de Decisão

| Condição / Regra | CT01 | CT02 | CT03 | CT04 |
|---|---|---|---|---|
| R1 — E-mail preenchido | S | N | S | S |
| R2 — Senha preenchida | S | S | N | S |
| R3 — Credenciais válidas | S | - | - | N |
| **Resultado esperado** | **Login realizado! Redirecionando…** | **Preencha e-mail e senha.** | **Preencha e-mail e senha.** | **E-mail ou senha inválidos.** |

## Casos de Teste Derivados

### CT01 — Credenciais válidas

| Campo | Valor |
|---|---|
| E-mail | luizfilipe@email.com |
| Senha | 123456 |

**Resultado esperado:** Mensagem "Login realizado! Redirecionando…" e redirecionamento para `index.html`

---

### CT02 — E-mail vazio

| Campo | Valor |
|---|---|
| E-mail | (vazio) |
| Senha | 123456 |

**Resultado esperado:** Mensagem "Preencha e-mail e senha."

---

### CT03 — Senha vazia

| Campo | Valor |
|---|---|
| E-mail | luizfilipe@email.com |
| Senha | (vazio) |

**Resultado esperado:** Mensagem "Preencha e-mail e senha."

---

### CT04 — Credenciais inválidas

| Campo | Valor |
|---|---|
| E-mail | luizfilipe@email.com |
| Senha | senhaerrada |

**Resultado esperado:** Mensagem "E-mail ou senha inválidos."