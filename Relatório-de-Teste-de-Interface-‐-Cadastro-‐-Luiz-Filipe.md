# Relatório de Teste de Interface — Cadastro

## Informações Gerais

- **Projeto:** NeyFinance
- **Ferramenta Utilizada:** Robot Framework + SeleniumLibrary
- **Data da Execução:** 12/06/2026
- **Responsável:** Luiz Filipe
- **Tela Testada:** register.html

---

## Objetivo

Validar o comportamento da tela de cadastro do sistema NeyFinance para diferentes entradas nos campos e-mail e senha, verificando se as mensagens de erro estão de acordo com o esperado no Particionamento de Equivalência modelado.

---

## Ambiente de Testes

| Item | Valor |
|---|---|
| Ferramenta | Robot Framework |
| Biblioteca | SeleniumLibrary |
| Navegador | Google Chrome |
| Ambiente | Localhost |
| URL | http://127.0.0.1:5500/register.html |
| Data de execução | 12/06/2026 |

---

## Casos de Teste Executados

| ID | Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
|---|---|---|---|---|
| CT01 | Cadastro com dados válidos | Redirecionamento para login.html | Redirecionamento para login.html | ✅ Aprovado |
| CT02 | E-mail sem @ | Informe um e-mail válido. | Informe um e-mail válido. | ✅ Aprovado |
| CT03 | E-mail vazio | Informe um e-mail válido. | Informe um e-mail válido. | ✅ Aprovado |
| CT04 | Senha curta | Mínimo de 8 caracteres. | Mínimo de 8 caracteres. | ✅ Aprovado |
| CT05 | Senha vazia | Mínimo de 8 caracteres. | Mínimo de 8 caracteres. | ✅ Aprovado |

---

## Evidências dos Testes

### CT01 — Cadastro com dados válidos

**Dados de entrada**
| Campo | Valor |
|---|---|
| Nome | Luiz Filipe |
| E-mail | luizfilipe2@email.com |
| Senha | 12345678 |
| Confirmar Senha | 12345678 |

**Resultado obtido:** Cadastro realizado com sucesso e redirecionamento para `login.html`.

**Status:** ✅ Aprovado

---

### CT02 — E-mail sem @

**Dados de entrada**
| Campo | Valor |
|---|---|
| Nome | Luiz Filipe |
| E-mail | luizfilipeemail.com |
| Senha | 12345678 |
| Confirmar Senha | 12345678 |

**Resultado obtido:** Mensagem "Informe um e-mail válido." exibida abaixo do campo e-mail.

**Status:** ✅ Aprovado

---

### CT03 — E-mail vazio

**Dados de entrada**
| Campo | Valor |
|---|---|
| Nome | Luiz Filipe |
| E-mail | (vazio) |
| Senha | 12345678 |
| Confirmar Senha | 12345678 |

**Resultado obtido:** Mensagem "Informe um e-mail válido." exibida abaixo do campo e-mail.

**Status:** ✅ Aprovado

---

### CT04 — Senha curta

**Dados de entrada**
| Campo | Valor |
|---|---|
| Nome | Luiz Filipe |
| E-mail | luizfilipe@email.com |
| Senha | 123 |
| Confirmar Senha | 123 |

**Resultado obtido:** Mensagem "Mínimo de 8 caracteres." exibida abaixo do campo senha.

**Status:** ✅ Aprovado

---

### CT05 — Senha vazia

**Dados de entrada**
| Campo | Valor |
|---|---|
| Nome | Luiz Filipe |
| E-mail | luizfilipe@email.com |
| Senha | (vazio) |
| Confirmar Senha | (vazio) |

**Resultado obtido:** Mensagem "Mínimo de 8 caracteres." exibida abaixo do campo senha.

**Status:** ✅ Aprovado

---

## Resumo da Execução

| Métrica | Quantidade |
|---|---|
| Total de Testes | 5 |
| Testes Aprovados | 5 |
| Testes Reprovados | 0 |
| Taxa de Sucesso | 100% |

---

## Conclusão

Os testes automatizados executados na tela de cadastro utilizando Robot Framework e SeleniumLibrary apresentaram conformidade com o comportamento esperado. Todos os cenários definidos no Particionamento de Equivalência foram validados com sucesso.
