# Relatório de Teste de Interface de Usuário – Transição de Estados (Login)

## Objetivo

Validar o comportamento da tela de login do sistema NeyFinance utilizando a técnica de **Teste de Transição de Estados**, verificando a mudança entre os estados de acesso negado e acesso autorizado.

---

## Ambiente de Teste

| Item | Valor |
|--------|--------|
| Aplicação | NeyFinance |
| Ferramenta | Robot Framework |
| Biblioteca | SeleniumLibrary |
| Navegador | Google Chrome |
| Tipo de Teste | Interface de Usuário |
| Técnica Aplicada | Transição de Estados |

---

## Casos de Teste Executados

### CT01 – Login válido

**Estado Inicial:** Usuário deslogado

**Ação:** Informar credenciais válidas e realizar login.

**Resultado Esperado:** Sistema autentica o usuário e permite acesso.

**Resultado Obtido:** Sucesso.

---

### CT02 – Senha incorreta

**Estado Inicial:** Usuário deslogado

**Ação:** Informar senha inválida.

**Resultado Esperado:** Sistema impede autenticação.

**Resultado Obtido:** Sucesso.

---

### CT03 – Usuário inexistente

**Estado Inicial:** Usuário deslogado

**Ação:** Informar e-mail não cadastrado.

**Resultado Esperado:** Sistema impede autenticação.

**Resultado Obtido:** Sucesso.

---

### CT04 – Correção de credenciais após erro

**Estado Inicial:** Tentativa de login inválida.

**Ação:**

1. Realizar login com senha incorreta.
2. Corrigir as credenciais.
3. Realizar novo login.

**Resultado Esperado:** Sistema permite autenticação após correção dos dados.

**Resultado Obtido:** Sucesso.

---

## Evidências da Execução

### Resumo da Execução

```text
4 tests, 4 passed, 0 failed
```

### Arquivos Gerados

- report.html
- log.html
- output.xml

---

## Evidências Visuais

### Execução no Terminal

> Inserir print da execução mostrando:

```text
4 tests, 4 passed, 0 failed
```

### Report do Robot Framework

<img width="866" height="668" alt="image" src="https://github.com/user-attachments/assets/042a9419-3a82-4ad7-9e3a-a0f19cabc8d6" />


### Log da Execução

<img width="1911" height="661" alt="image" src="https://github.com/user-attachments/assets/83bc9dcf-ed01-447e-9b49-29b888c669d6" />

---

## Script Utilizado

**Arquivo:**

```text
teste-ui/login-transicao-estados.robot
```

**Link para o Script:**

```text
https://github.com/Victordev154/NeyFinance/blob/main/teste-ui/login-transicao-estados.robot
```

---

## Arquivos de Evidência

Adicionar os links reais após subir os arquivos para o GitHub:

```markdown
- [report.html](LINK_DO_REPORT)
- [log.html](LINK_DO_LOG)
- [output.xml](LINK_DO_OUTPUT)
```

---

## Conclusão

O teste de interface baseado na técnica de **Transição de Estados** foi executado com sucesso. Todos os cenários planejados apresentaram o comportamento esperado, validando o fluxo de autenticação do sistema NeyFinance.

### Resultado Final

| Total de Testes | Aprovados | Reprovados |
|----------------|-----------|-----------|
| 4 | 4 | 0 |

---