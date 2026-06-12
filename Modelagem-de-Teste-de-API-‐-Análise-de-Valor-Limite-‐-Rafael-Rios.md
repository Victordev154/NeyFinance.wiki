# Modelagem de Teste de API - Análise de Valor Limite

## Técnica Utilizada

### Análise de Valor Limite

A técnica de Análise de Valor Limite consiste em testar valores próximos aos limites aceitos pelo sistema, pois é nesses pontos que normalmente ocorrem falhas de validação.

---

## Endpoint Testado

### POST /usuarios

Responsável pelo cadastro de novos usuários no sistema NeyFinance.

---

## Regra de Negócio Avaliada

O campo **senha** deve possuir entre 6 e 20 caracteres.

---

## Valores de Teste

| Cenário | Quantidade de Caracteres | Resultado Esperado |
|----------|-------------------------|-------------------|
| Abaixo do limite | 5 | Rejeitar cadastro |
| Limite mínimo | 6 | Permitir cadastro |
| Acima do limite mínimo | 7 | Permitir cadastro |
| Abaixo do limite máximo | 19 | Permitir cadastro |
| Limite máximo | 20 | Permitir cadastro |
| Acima do limite | 21 | Rejeitar cadastro |

---

## Casos de Teste

| ID | Cenário | Entrada | Resultado Esperado |
|----|----------|----------|-------------------|
| CT001 | Senha com 5 caracteres | "12345" | Status 400 |
| CT002 | Senha com 6 caracteres | "123456" | Status 201 |
| CT003 | Senha com 7 caracteres | "1234567" | Status 201 |
| CT004 | Senha com 19 caracteres | Senha válida | Status 201 |
| CT005 | Senha com 20 caracteres | Senha válida | Status 201 |
| CT006 | Senha com 21 caracteres | Senha inválida | Status 400 |

---

## Massa de Dados

### Cadastro Válido

```json
{
  "nome": "Usuário Teste",
  "email": "teste@neyfinance.com",
  "senha": "123456"
}
```

### Cadastro Inválido

```json
{
  "nome": "Usuário Teste",
  "email": "teste@neyfinance.com",
  "senha": "12345"
}
```

---

## Critérios de Aprovação

- O sistema deve aceitar senhas entre 6 e 20 caracteres.
- O sistema deve rejeitar senhas com menos de 6 caracteres.
- O sistema deve rejeitar senhas com mais de 20 caracteres.
- Os códigos HTTP retornados devem ser compatíveis com cada cenário.

---

## Justificativa da Técnica

A Análise de Valor Limite foi escolhida porque a validação de tamanho de campos é uma das situações mais comuns para aplicação dessa técnica. Os testes concentram-se nos pontos de maior probabilidade de falha, aumentando a eficiência da validação.

---

## Resultado Esperado

O endpoint deve aceitar apenas valores dentro dos limites definidos pelas regras de negócio, garantindo a integridade dos dados cadastrados no sistema.