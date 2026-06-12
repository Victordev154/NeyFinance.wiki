# Relatório de Teste de Interface — Login

## Informações Gerais

- **Projeto:** NeyFinance
- **Ferramenta Utilizada:** Robot Framework + SeleniumLibrary
- **Data da Execução:** 12/06/2026
- **Responsável:** Luiz Filipe
- **Tela Testada:** login.html

---

## Objetivo

Validar o comportamento da tela de login do sistema NeyFinance para diferentes combinações de entrada, verificando se as mensagens exibidas estão de acordo com o esperado na Tabela de Decisão modelada.

---

## Ambiente de Testes

| Item | Valor |
|---|---|
| Ferramenta | Robot Framework |
| Biblioteca | SeleniumLibrary |
| Navegador | Google Chrome |
| Ambiente | Localhost |
| URL | http://127.0.0.1:5500/login.html |
| Data de execução | 12/06/2026 |

---

## Casos de Teste Executados

| ID | Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
|---|---|---|---|---|
| CT01 | Login com credenciais válidas | Login realizado! Redirecionando… | Login realizado! Redirecionando… | ✅ Aprovado |
| CT02 | E-mail vazio | Preencha e-mail e senha. | Preencha e-mail e senha. | ✅ Aprovado |
| CT03 | Senha vazia | Preencha e-mail e senha. | Preencha e-mail e senha. | ✅ Aprovado |
| CT04 | Credenciais inválidas | E-mail ou senha inválidos. | E-mail ou senha inválidos. | ✅ Aprovado |

---

## Evidências dos Testes

### CT01 — Login com credenciais válidas

**Dados de entrada**
| Campo | Valor |
|---|---|
| E-mail | luizfilipe@email.com |
| Senha | 123456 |

**Resultado obtido:** Mensagem "Login realizado! Redirecionando…" exibida com sucesso e redirecionamento para `index.html`.

**Status:** ✅ Aprovado

---

### CT02 — E-mail vazio

**Dados de entrada**
| Campo | Valor |
|---|---|
| E-mail | (vazio) |
| Senha | 123456 |

**Resultado obtido:** Mensagem "Preencha e-mail e senha." exibida corretamente.

**Status:** ✅ Aprovado

---

### CT03 — Senha vazia

**Dados de entrada**
| Campo | Valor |
|---|---|
| E-mail | luizfilipe@email.com |
| Senha | (vazio) |

**Resultado obtido:** Mensagem "Preencha e-mail e senha." exibida corretamente.

**Status:** ✅ Aprovado

---

### CT04 — Credenciais inválidas

**Dados de entrada**
| Campo | Valor |
|---|---|
| E-mail | luizfilipe@email.com |
| Senha | senhaerrada |

**Resultado obtido:** Mensagem "E-mail ou senha inválidos." exibida corretamente.

**Status:** ✅ Aprovado

---

## Resumo da Execução

| Métrica | Quantidade |
|---|---|
| Total de Testes | 4 |
| Testes Aprovados | 4 |
| Testes Reprovados | 0 |
| Taxa de Sucesso | 100% |

---

## Conclusão

Os testes automatizados executados na tela de login utilizando Robot Framework e SeleniumLibrary apresentaram conformidade com o comportamento esperado. Todos os cenários definidos na Tabela de Decisão foram validados com sucesso.

---

## Referências

- [Modelagem de Teste de Interface - Tabela de Decisão - Login - Luiz Filipe](https://github.com/Victordev154/NeyFinance/wiki/Modelagem-de-Teste-de-Interface---Tabela-de-Decis%C3%A3o---Login---Luiz-Filipe)
- [Script de Teste de Interface - Login - Luiz Filipe](https://github.com/Victordev154/NeyFinance/blob/main/tests/login_test.robot)