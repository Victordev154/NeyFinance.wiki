# Modelagem de Teste de Interface - Análise de Valor Limite

## Técnica Utilizada

### Análise de Valor Limite

A técnica de Análise de Valor Limite consiste em testar valores próximos aos limites definidos pelas regras de negócio, pois é nesses pontos que normalmente ocorrem falhas de validação.

---

## Funcionalidade Testada

### Tela de Cadastro de Usuário

A tela de cadastro permite que novos usuários criem uma conta no sistema NeyFinance.

---

## Regra de Negócio Avaliada

O campo **Senha** deve possuir no mínimo 6 caracteres e no máximo 20 caracteres.

---

## Valores de Teste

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

| ID | Cenário | Valor Testado | Resultado Esperado |
|----|----------|--------------|-------------------|
| CT001 | Senha com 5 caracteres | 12345 | Exibir mensagem de erro |
| CT002 | Senha com 6 caracteres | 123456 | Permitir cadastro |
| CT003 | Senha com 7 caracteres | 1234567 | Permitir cadastro |
| CT004 | Senha com 19 caracteres | Senha válida | Permitir cadastro |
| CT005 | Senha com 20 caracteres | Senha válida | Permitir cadastro |
| CT006 | Senha com 21 caracteres | Senha inválida | Exibir mensagem de erro |

---

## Critérios de Aprovação

- O sistema deve aceitar senhas entre 6 e 20 caracteres.
- O sistema deve rejeitar senhas menores que 6 caracteres.
- O sistema deve rejeitar senhas maiores que 20 caracteres.
- As mensagens de validação devem ser exibidas corretamente na interface.

---

## Justificativa da Técnica

A Análise de Valor Limite foi escolhida porque a principal regra da funcionalidade envolve restrições de tamanho de campo. Os testes concentram-se nos limites mínimo e máximo permitidos, aumentando a probabilidade de identificar falhas de validação.

---

## Resultado Esperado

A interface deve permitir o cadastro apenas quando a senha estiver dentro dos limites estabelecidos pelas regras de negócio do sistema.