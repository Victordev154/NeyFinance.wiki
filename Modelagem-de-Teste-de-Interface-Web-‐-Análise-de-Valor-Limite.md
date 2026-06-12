# Modelagem de Teste de Interface Web - Análise de Valor Limite

## Técnica Utilizada

### Análise de Valor Limite

A técnica de Análise de Valor Limite consiste em validar entradas próximas aos limites definidos pelas regras de negócio, uma vez que essas regiões possuem maior probabilidade de apresentar defeitos.

---

## Funcionalidade Testada

### Tela de Cadastro de Usuário

A funcionalidade permite o cadastro de novos usuários no sistema NeyFinance.

---

## Regra de Negócio Avaliada

O campo **Senha** deve possuir no mínimo **6 caracteres** e no máximo **20 caracteres**.

---

## Valores Limite

| Cenário | Quantidade de Caracteres | Resultado Esperado |
|----------|-------------------------|-------------------|
| Abaixo do limite mínimo | 5 | Cadastro rejeitado |
| Limite mínimo | 6 | Cadastro permitido |
| Acima do limite mínimo | 7 | Cadastro permitido |
| Abaixo do limite máximo | 19 | Cadastro permitido |
| Limite máximo | 20 | Cadastro permitido |
| Acima do limite máximo | 21 | Cadastro rejeitado |

---

## Casos de Teste

### CT01 - Senha abaixo do limite mínimo

| Campo | Valor |
|---------|---------|
| Nome | João Silva |
| Email | joao@email.com |
| Senha | 12345 |
| Confirmar Senha | 12345 |

**Resultado Esperado:**

Mensagem informando que a senha deve possuir no mínimo 6 caracteres.

---

### CT02 - Senha no limite mínimo

| Campo | Valor |
|---------|---------|
| Nome | João Silva |
| Email | joao@email.com |
| Senha | 123456 |
| Confirmar Senha | 123456 |

**Resultado Esperado:**

Cadastro realizado com sucesso.

---

### CT03 - Senha acima do limite mínimo

| Campo | Valor |
|---------|---------|
| Nome | João Silva |
| Email | joao@email.com |
| Senha | 1234567 |
| Confirmar Senha | 1234567 |

**Resultado Esperado:**

Cadastro realizado com sucesso.

---

### CT04 - Senha abaixo do limite máximo

| Campo | Valor |
|---------|---------|
| Nome | João Silva |
| Email | joao@email.com |
| Senha | 1234567890123456789 |
| Confirmar Senha | 1234567890123456789 |

**Resultado Esperado:**

Cadastro realizado com sucesso.

---

### CT05 - Senha no limite máximo

| Campo | Valor |
|---------|---------|
| Nome | João Silva |
| Email | joao@email.com |
| Senha | 12345678901234567890 |
| Confirmar Senha | 12345678901234567890 |

**Resultado Esperado:**

Cadastro realizado com sucesso.

---

### CT06 - Senha acima do limite máximo

| Campo | Valor |
|---------|---------|
| Nome | João Silva |
| Email | joao@email.com |
| Senha | 123456789012345678901 |
| Confirmar Senha | 123456789012345678901 |

**Resultado Esperado:**

Mensagem informando que a senha deve possuir no máximo 20 caracteres.

---

## Critérios de Aprovação

- O sistema deve aceitar senhas entre 6 e 20 caracteres.
- O sistema deve rejeitar senhas menores que 6 caracteres.
- O sistema deve rejeitar senhas maiores que 20 caracteres.
- As mensagens de validação devem ser exibidas corretamente na interface.

---

## Justificativa da Técnica

A Análise de Valor Limite foi utilizada por ser adequada para validar restrições de tamanho de campos, concentrando os testes nos pontos de maior probabilidade de ocorrência de falhas.

---

## Resultado Esperado

A interface deve respeitar integralmente os limites definidos para o campo senha, permitindo apenas valores válidos e rejeitando entradas fora da faixa permitida.