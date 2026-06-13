# Relatório de Execução dos Testes de Interface

## Informações Gerais

| Item | Valor |
|--------|--------|
| Projeto | NeyFinance |
| Ferramenta | Robot Framework + SeleniumLibrary |
| Ambiente | Aplicação Web |
| Data da Execução | DD/MM/AAAA |

---

## Objetivo

Validar o funcionamento da tela de login utilizando os casos de teste derivados da modelagem por Transição de Estados.

---

## Casos Executados

| ID | Cenário | Resultado |
|----|----------|------------|
| CT01 | Login com credenciais válidas | Aprovado |
| CT02 | Login com senha incorreta | Aprovado |
| CT03 | Correção após erro de login | Aprovado |

---

## Evidências de Execução

### CT01 - Login com sucesso

**Entrada**
- E-mail válido
- Senha válida

**Resultado Esperado**
- Redirecionamento para a página inicial.

**Resultado Obtido**
- Usuário autenticado com sucesso.
- Página principal carregada corretamente.

**Status:** PASS

---

### CT02 - Login com senha incorreta

**Entrada**
- E-mail válido
- Senha incorreta

**Resultado Esperado**
- Exibição de mensagem de erro.

**Resultado Obtido**
- Mensagem "Credenciais inválidas" exibida ao usuário.

**Status:** PASS

---

### CT03 - Correção após erro

**Entrada**
1. Login com senha incorreta.
2. Correção da senha.
3. Nova tentativa de login.

**Resultado Esperado**
- Sistema permitir nova autenticação.

**Resultado Obtido**
- Usuário autenticado após corrigir os dados.

**Status:** PASS

---

## Falhas Encontradas

Nenhuma falha identificada durante a execução dos testes.

---

## Conclusão

Os testes de interface executados validaram com sucesso o fluxo de autenticação da aplicação, confirmando o comportamento esperado para os cenários modelados.