# Modelagem de Teste de Interface — Particionamento de Equivalência

## Tela Testada
Tela de Cadastro — `register.html`

## Descrição
Validação do comportamento da tela de cadastro do sistema NeyFinance para diferentes entradas no campo e-mail e senha.

## Interface

A tela de cadastro possui os seguintes elementos:
- Campo **Nome** (id=f-nome)
- Campo **E-mail** (id=f-email)
- Campo **Senha** (id=f-senha)
- Campo **Confirmar Senha** (id=f-confirma)
- Botão **Criar conta** (type=submit)
- Área de **mensagem de erro** (id=alert-msg)

## Partições de Equivalência — Campo E-mail

| Índice | Partição | Descrição | Resultado Esperado |
|---|---|---|---|
| P1 | E-mail válido | E-mail em formato correto com @ e domínio | Cadastro realizado com sucesso |
| P2 | E-mail sem @ | E-mail sem o caractere @ | Informe um e-mail válido. |
| P3 | E-mail vazio | Campo e-mail não preenchido | Informe um e-mail válido. |

## Partições de Equivalência — Campo Senha

| Índice | Partição | Descrição | Resultado Esperado |
|---|---|---|---|
| P4 | Senha válida | Senha com 8 ou mais caracteres | Cadastro realizado com sucesso |
| P5 | Senha curta | Senha com menos de 8 caracteres | Mínimo de 8 caracteres. |
| P6 | Senha vazia | Campo senha não preenchido | Mínimo de 8 caracteres. |

## Casos de Teste

### CT01 — Partição P1: E-mail válido e senha válida

| Campo | Valor |
|---|---|
| Nome | Luiz Filipe |
| E-mail | luizfilipe@email.com |
| Senha | 12345678 |
| Confirmar Senha | 12345678 |

**Resultado esperado:** Cadastro realizado com sucesso. Redirecionando para login.html

---

### CT02 — Partição P2: E-mail sem @

| Campo | Valor |
|---|---|
| Nome | Luiz Filipe |
| E-mail | luizfilipeemail.com |
| Senha | 12345678 |
| Confirmar Senha | 12345678 |

**Resultado esperado:** Mensagem "Informe um e-mail válido." exibida abaixo do campo e-mail

---

### CT03 — Partição P3: E-mail vazio

| Campo | Valor |
|---|---|
| Nome | Luiz Filipe |
| E-mail | (vazio) |
| Senha | 12345678 |
| Confirmar Senha | 12345678 |

**Resultado esperado:** Mensagem "Informe um e-mail válido." exibida abaixo do campo e-mail

---

### CT04 — Partição P5: Senha curta

| Campo | Valor |
|---|---|
| Nome | Luiz Filipe |
| E-mail | luizfilipe@email.com |
| Senha | 123 |
| Confirmar Senha | 123 |

**Resultado esperado:** Mensagem "Mínimo de 8 caracteres." exibida abaixo do campo senha

---

### CT05 — Partição P6: Senha vazia

| Campo | Valor |
|---|---|
| Nome | Luiz Filipe |
| E-mail | luizfilipe@email.com |
| Senha | (vazio) |
| Confirmar Senha | (vazio) |

**Resultado esperado:** Mensagem "Mínimo de 8 caracteres." exibida abaixo do campo senha