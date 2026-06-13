# Modelagem de Teste de Interface - Tabela de Decisão

## Técnica Utilizada

Tabela de Decisão

## Funcionalidade Testada

Tela de Login do NeyFinance

## Objetivo

Validar o comportamento da interface de login considerando diferentes combinações de e-mail e senha.

---

## Condições

| Condição | Descrição |
|-----------|------------|
| C1 | E-mail preenchido |
| C2 | Senha preenchida |
| C3 | Credenciais válidas |

---

## Ações

| Ação | Descrição |
|---------|------------|
| A1 | Permitir login |
| A2 | Exibir mensagem de erro |
| A3 | Exibir validação de campo obrigatório |

---

## Tabela de Decisão

| Condições / Ações | R1 | R2 | R3 | R4 |
|-------------------|----|----|----|----|
| E-mail preenchido | S | S | S | N |
| Senha preenchida | S | S | N | S |
| Credenciais válidas | S | N | - | - |
| Permitir login | X | - | - | - |
| Mensagem de erro | - | X | - | - |
| Campo obrigatório | - | - | X | X |

---

## Casos de Teste

### CT01 - Login válido

**Dados**
- E-mail válido
- Senha válida

**Resultado Esperado**
- Usuário autenticado com sucesso.

---

### CT02 - Senha incorreta

**Dados**
- E-mail válido
- Senha inválida

**Resultado Esperado**
- Exibição de mensagem de erro.

---

### CT03 - Senha não informada

**Dados**
- E-mail válido
- Senha vazia

**Resultado Esperado**
- Exibição de validação de campo obrigatório.

---

### CT04 - E-mail não informado

**Dados**
- E-mail vazio
- Senha preenchida

**Resultado Esperado**
- Exibição de validação de campo obrigatório.

---

## Critério de Aceitação

- O sistema deve permitir acesso apenas com credenciais válidas.
- Campos obrigatórios devem ser validados.
- Mensagens de erro devem ser exibidas adequadamente.