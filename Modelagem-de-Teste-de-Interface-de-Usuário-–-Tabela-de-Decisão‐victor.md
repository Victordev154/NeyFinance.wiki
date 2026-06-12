# Modelagem de Teste de Interface de Usuário – Tabela de Decisão

## Objetivo

Validar o comportamento da tela de login considerando diferentes combinações de usuário e senha.

---

## Técnica Utilizada

### Tabela de Decisão

A técnica de Tabela de Decisão permite testar combinações de condições e verificar se o sistema executa a ação esperada para cada regra.

---

## Funcionalidade Testada

Tela de Login

---

## Condições

| Condição | Descrição |
|-----------|-----------|
| C1 | Usuário cadastrado |
| C2 | Senha correta |

---

## Ações

| Ação | Descrição |
|--------|--------|
| A1 | Permitir acesso ao sistema |
| A2 | Exibir mensagem de erro |

---

## Tabela de Decisão

| Condições / Regras | R1 | R2 | R3 | R4 |
|--------------------|----|----|----|----|
| Usuário cadastrado | S | S | N | N |
| Senha correta | S | N | S | N |
| Permitir acesso | X | | | |
| Exibir erro | | X | X | X |

---

## Casos de Teste

### CT01 – Login válido

**Entrada**

```text
Usuário cadastrado
Senha correta
```

**Resultado Esperado**

```text
Usuário acessa o sistema com sucesso
```

---

### CT02 – Senha incorreta

**Entrada**

```text
Usuário cadastrado
Senha incorreta
```

**Resultado Esperado**

```text
Mensagem de erro de autenticação
```

---

### CT03 – Usuário inexistente

**Entrada**

```text
Usuário inexistente
Senha correta
```

**Resultado Esperado**

```text
Mensagem de erro de autenticação
```

---

### CT04 – Usuário inexistente e senha incorreta

**Entrada**

```text
Usuário inexistente
Senha incorreta
```

**Resultado Esperado**

```text
Mensagem de erro de autenticação
```

---

## Critérios de Aceitação

- Apenas usuários válidos devem acessar o sistema.
- Credenciais inválidas devem ser rejeitadas.
- O sistema deve apresentar mensagem de erro quando necessário.