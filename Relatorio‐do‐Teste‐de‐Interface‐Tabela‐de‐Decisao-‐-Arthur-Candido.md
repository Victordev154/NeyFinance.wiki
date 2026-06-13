# Relatório do Teste de Interface - Tabela de Decisão

## Informações da Execução

| Item | Valor |
|--------|--------|
| Projeto | NeyFinance |
| Ferramenta | Robot Framework + SeleniumLibrary |
| Técnica | Tabela de Decisão |
| Funcionalidade | Login |
| Data | DD/MM/AAAA |

---

## Resumo da Execução

| Caso de Teste | Cenário | Resultado |
|---------------|----------|------------|
| CT01 | Login válido | PASS |
| CT02 | Senha incorreta | PASS |
| CT03 | Senha não informada | PASS |
| CT04 | E-mail não informado | PASS |

---

## Evidências dos Testes

### CT01 - Login Válido

**Dados Utilizados**
- E-mail válido
- Senha válida

**Resultado Esperado**
- Usuário autenticado com sucesso.

**Resultado Obtido**
- Sistema realizou login e redirecionou para a área principal.

**Status:** PASS

---

### CT02 - Senha Incorreta

**Dados Utilizados**
- E-mail válido
- Senha inválida

**Resultado Esperado**
- Exibição de mensagem de erro.

**Resultado Obtido**
- Mensagem "Credenciais inválidas" exibida corretamente.

**Status:** PASS

---

### CT03 - Senha Não Informada

**Dados Utilizados**
- E-mail preenchido
- Senha vazia

**Resultado Esperado**
- Exibição de validação de campo obrigatório.

**Resultado Obtido**
- Sistema impediu o login e exibiu a mensagem de validação.

**Status:** PASS

---

### CT04 - E-mail Não Informado

**Dados Utilizados**
- E-mail vazio
- Senha preenchida

**Resultado Esperado**
- Exibição de validação de campo obrigatório.

**Resultado Obtido**
- Sistema impediu o login e exibiu a mensagem de validação.

**Status:** PASS

---

## Falhas Encontradas

Nenhuma falha foi identificada durante a execução dos testes.

---

## Conclusão

Os testes executados validaram corretamente as regras definidas na Tabela de Decisão para a funcionalidade de login. Todos os cenários apresentaram o comportamento esperado.