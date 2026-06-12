# Modelagem de Teste de Interface Web - Análise de Valor Limite no Campo Nome

## Técnica Utilizada

### Análise de Valor Limite

A técnica de Análise de Valor Limite consiste em validar entradas próximas aos limites definidos pelas regras de negócio, aumentando a probabilidade de identificar falhas de validação.

---

## Funcionalidade Testada

### Tela de Cadastro de Usuário

Validação do campo **Nome Completo**.

---

## Regra de Negócio Avaliada

O campo **Nome Completo** deve possuir entre **3 e 100 caracteres**.

---

## Valores Limite

| Cenário | Quantidade de Caracteres | Resultado Esperado |
|----------|-------------------------|-------------------|
| Abaixo do limite mínimo | 2 | Cadastro rejeitado |
| Limite mínimo | 3 | Cadastro permitido |
| Acima do limite mínimo | 4 | Cadastro permitido |
| Abaixo do limite máximo | 99 | Cadastro permitido |
| Limite máximo | 100 | Cadastro permitido |
| Acima do limite máximo | 101 | Cadastro rejeitado |

---

## Casos de Teste

### CT01 - Nome abaixo do limite mínimo

| Campo | Valor |
|---------|---------|
| Nome | Jo |
| Email | joao@email.com |
| Senha | 123456 |
| Confirmar Senha | 123456 |

**Resultado Esperado:**

Mensagem informando que o nome deve possuir no mínimo 3 caracteres.

---

### CT02 - Nome no limite mínimo

| Campo | Valor |
|---------|---------|
| Nome | Ana |
| Email | ana@email.com |
| Senha | 123456 |
| Confirmar Senha | 123456 |

**Resultado Esperado:**

Cadastro realizado com sucesso.

---

### CT03 - Nome acima do limite mínimo

| Campo | Valor |
|---------|---------|
| Nome | João |
| Email | joao@email.com |
| Senha | 123456 |
| Confirmar Senha | 123456 |

**Resultado Esperado:**

Cadastro realizado com sucesso.

---

### CT04 - Nome abaixo do limite máximo

| Campo | Valor |
|---------|---------|
| Nome | Nome com 99 caracteres |
| Email | teste@email.com |
| Senha | 123456 |
| Confirmar Senha | 123456 |

**Resultado Esperado:**

Cadastro realizado com sucesso.

---

### CT05 - Nome no limite máximo

| Campo | Valor |
|---------|---------|
| Nome | Nome com 100 caracteres |
| Email | teste@email.com |
| Senha | 123456 |
| Confirmar Senha | 123456 |

**Resultado Esperado:**

Cadastro realizado com sucesso.

---

### CT06 - Nome acima do limite máximo

| Campo | Valor |
|---------|---------|
| Nome | Nome com 101 caracteres |
| Email | teste@email.com |
| Senha | 123456 |
| Confirmar Senha | 123456 |

**Resultado Esperado:**

Mensagem informando que o nome excede o tamanho permitido.

---

## Critérios de Aprovação

- O sistema deve aceitar nomes entre 3 e 100 caracteres.
- O sistema deve rejeitar nomes menores que 3 caracteres.
- O sistema deve rejeitar nomes maiores que 100 caracteres.
- As mensagens de validação devem ser exibidas corretamente.

---

## Justificativa da Técnica

A Análise de Valor Limite foi utilizada para validar os extremos permitidos para o campo Nome Completo, verificando o comportamento da interface nos pontos de maior risco para ocorrência de falhas.

---

## Resultado Esperado

A interface deve aceitar apenas nomes dentro dos limites estabelecidos pelas regras de negócio e rejeitar entradas inválidas.