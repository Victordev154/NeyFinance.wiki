# Modelagem de Testes da API

## Técnica Aplicada: Partição de Equivalência (PE)

### Funcionalidade Testada

Endpoint de autenticação:

```http
POST /auth/login
```

### Regra de Negócio

O usuário deve informar:

- E-mail válido e cadastrado.
- Senha correta associada ao usuário.

---

# Tabela de Partições de Equivalência

| Partição | Descrição | Tipo |
|-----------|-----------|-----------|
| P1 | E-mail cadastrado e senha correta | Válida |
| P2 | E-mail cadastrado e senha incorreta | Inválida |
| P3 | E-mail não cadastrado | Inválida |
| P4 | E-mail não informado | Inválida |
| P5 | Senha não informada | Inválida |

---

# Casos de Teste Representantes das Partições

| Caso | Partição | Dados de Entrada | Resultado Esperado |
|---------|---------|---------|---------|
| CT001 | P1 | usuario@neyfinance.com / 123456 | HTTP 200 + Token |
| CT002 | P2 | usuario@neyfinance.com / senhaErrada | HTTP 401 |
| CT003 | P3 | inexistente@neyfinance.com / 123456 | HTTP 401 |
| CT004 | P4 | "" / 123456 | HTTP 400 |
| CT005 | P5 | usuario@neyfinance.com / "" | HTTP 400 |

---

# Massa de Dados

## CT001 – Partição Válida

```json
{
  "email": "usuario@neyfinance.com",
  "senha": "123456"
}
```

---

## CT002 – Senha Incorreta

```json
{
  "email": "usuario@neyfinance.com",
  "senha": "senhaErrada"
}
```

---

## CT003 – Usuário Inexistente

```json
{
  "email": "inexistente@neyfinance.com",
  "senha": "123456"
}
```

---

## CT004 – E-mail Não Informado

```json
{
  "email": "",
  "senha": "123456"
}
```

---

## CT005 – Senha Não Informada

```json
{
  "email": "usuario@neyfinance.com",
  "senha": ""
}
```

---

# Critério de Aprovação

- Cada partição deve ser validada por pelo menos um caso de teste representante.
- A API deve retornar o código HTTP esperado para cada partição.
- Não devem ocorrer erros internos (HTTP 500).
- As mensagens de erro devem ser consistentes com a regra de negócio.

# Conclusão

A técnica de Partição de Equivalência foi aplicada ao endpoint de autenticação, identificando uma partição válida e quatro partições inválidas. Cada partição possui um caso de teste representante para validar o comportamento esperado da API.