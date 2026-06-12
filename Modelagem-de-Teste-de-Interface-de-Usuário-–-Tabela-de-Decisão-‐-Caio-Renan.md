# Modelagem de Teste de Interface de Usuário – Tabela de Decisão

## Técnica Utilizada

### Tabela de Decisão

A técnica de Tabela de Decisão é utilizada para validar diferentes combinações de condições de entrada e seus respectivos resultados esperados.

---

## Funcionalidade Testada

### Tela de Login

Validação das combinações possíveis entre e-mail e senha.

---

## Regras de Negócio

Para que o login seja realizado com sucesso:

- O e-mail deve estar cadastrado.
- A senha deve estar correta.

Caso alguma condição não seja atendida, o acesso deve ser negado.

---

## Tabela de Decisão

| Condição | Regra 1 | Regra 2 | Regra 3 | Regra 4 |
|-----------|---------|---------|---------|---------|
| E-mail cadastrado | Sim | Sim | Não | Não |
| Senha correta | Sim | Não | Sim | Não |
| Login realizado | Sim | Não | Não | Não |

---

## Casos de Teste

### CT01 – Login válido

| Campo | Valor |
|---------|---------|
| E-mail | usuario@teste.com |
| Senha | 123456 |

**Resultado Esperado:**

Login realizado com sucesso.

---

### CT02 – Senha incorreta

| Campo | Valor |
|---------|---------|
| E-mail | usuario@teste.com |
| Senha | senhaerrada |

**Resultado Esperado:**

Acesso negado.

---

### CT03 – Usuário inexistente

| Campo | Valor |
|---------|---------|
| E-mail | inexistente@teste.com |
| Senha | 123456 |

**Resultado Esperado:**

Acesso negado.

---

### CT04 – Usuário inexistente e senha incorreta

| Campo | Valor |
|---------|---------|
| E-mail | inexistente@teste.com |
| Senha | senhaerrada |

**Resultado Esperado:**

Acesso negado.

---

## Critérios de Aprovação

- O sistema deve permitir login apenas quando as duas condições forem verdadeiras.
- O sistema deve bloquear o acesso em todas as demais combinações.
- As mensagens de erro devem ser apresentadas corretamente.

---

## Justificativa da Técnica

A Tabela de Decisão foi escolhida porque o comportamento da funcionalidade depende da combinação de múltiplas condições (e-mail e senha), sendo uma técnica adequada para validar regras de autenticação.

---

## Resultado Esperado

O sistema deve autenticar somente usuários com credenciais válidas e rejeitar todas as demais combinações de entrada.