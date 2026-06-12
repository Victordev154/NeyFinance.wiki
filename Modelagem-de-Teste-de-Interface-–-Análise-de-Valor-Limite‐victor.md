# Modelagem de Teste de Interface – Análise de Valor Limite

## Objetivo

Validar os limites aceitos pelo campo senha na tela de cadastro de usuários.

---

# Técnica Utilizada

## Análise de Valor Limite

A técnica verifica o comportamento do sistema nos limites mínimo e máximo permitidos para um campo.

---

# Funcionalidade Testada

Cadastro de Usuário

---

# Regra de Negócio

A senha deve possuir entre **8 e 20 caracteres**.

---

# Valores de Teste

| Caso | Quantidade de Caracteres | Resultado Esperado |
|--------|--------|--------|
| CT01 | 7 | Rejeitar |
| CT02 | 8 | Aceitar |
| CT03 | 9 | Aceitar |
| CT04 | 19 | Aceitar |
| CT05 | 20 | Aceitar |
| CT06 | 21 | Rejeitar |

---

# Casos de Teste

## CT01 – Senha abaixo do limite

| Campo | Valor |
|---------|---------|
| Nome | João Silva |
| Email | joao@email.com |
| Senha | 1234567 |

**Resultado Esperado**

```text
Senha inválida
```

---

## CT02 – Senha no limite mínimo

| Campo | Valor |
|---------|---------|
| Nome | João Silva |
| Email | joao@email.com |
| Senha | 12345678 |

**Resultado Esperado**

```text
Cadastro realizado com sucesso
```

---

## CT03 – Senha acima do limite mínimo

| Campo | Valor |
|---------|---------|
| Nome | João Silva |
| Email | joao@email.com |
| Senha | 123456789 |

**Resultado Esperado**

```text
Cadastro realizado com sucesso
```

---

## CT04 – Senha próxima ao limite máximo

**Resultado Esperado**

```text
Cadastro realizado com sucesso
```

---

## CT05 – Senha no limite máximo

**Resultado Esperado**

```text
Cadastro realizado com sucesso
```

---

## CT06 – Senha acima do limite máximo

**Resultado Esperado**

```text
Senha inválida
```

---

# Critérios de Aceitação

- O sistema deve aceitar senhas entre 8 e 20 caracteres.
- O sistema deve rejeitar senhas menores que 8 caracteres.
- O sistema deve rejeitar senhas maiores que 20 caracteres.