# Relatório de Teste de Interface Web - Cadastro de Usuário

## Informações Gerais

| Item | Valor |
|--------|--------|
| Projeto | NeyFinance |
| Funcionalidade Testada | Cadastro de Usuário |
| Técnica Aplicada | Análise de Valor Limite |
| Ferramenta | Robot Framework |
| Biblioteca | SeleniumLibrary |
| Navegador | Google Chrome |
| Data da Execução | 12/06/2026 |

---

## Objetivo

Validar o comportamento do campo **Senha** da tela de cadastro de usuários, verificando o tratamento dos limites mínimo e máximo definidos pelas regras de negócio.

---

## Casos de Teste Executados

| ID | Cenário | Resultado Esperado | Resultado Obtido | Status |
|----|----------|-------------------|------------------|--------|
| CT01 | Senha com 5 caracteres | Exibir mensagem de erro | Mensagem exibida corretamente | ✅ Aprovado |
| CT02 | Senha com 6 caracteres | Cadastro realizado com sucesso | Cadastro realizado | ✅ Aprovado |
| CT03 | Senha com 21 caracteres | Exibir mensagem de erro | Mensagem exibida corretamente | ✅ Aprovado |

---

## Evidências dos Testes

### CT01 - Senha abaixo do limite mínimo

**Dados Informados**

```text
Nome: João Silva
Email: joao@email.com
Senha: 12345
Confirmar Senha: 12345
```

**Resultado Obtido**

```text
Senha deve possuir no mínimo 6 caracteres.
```

---

### CT02 - Senha no limite mínimo

**Dados Informados**

```text
Nome: João Silva
Email: joao@email.com
Senha: 123456
Confirmar Senha: 123456
```

**Resultado Obtido**

```text
Cadastro realizado com sucesso.
```

---

### CT03 - Senha acima do limite máximo

**Dados Informados**

```text
Nome: João Silva
Email: joao@email.com
Senha: 123456789012345678901
Confirmar Senha: 123456789012345678901
```

**Resultado Obtido**

```text
Senha deve possuir no máximo 20 caracteres.
```

---

## Arquivos de Evidência

Os seguintes arquivos foram gerados pelo Robot Framework durante a execução dos testes:

| Arquivo | Descrição |
|----------|------------|
| report.html | Resumo executivo dos testes |
| log.html | Log detalhado da execução |
| output.xml | Resultado bruto da execução |

### Links dos Arquivos

- report.html
- log.html
- output.xml

> Os links devem apontar para os arquivos armazenados no repositório GitHub.

---

## Comando Utilizado

```bash
robot testes-ui/cadastro-valor-limite.robot
```

---

## Resumo dos Resultados

| Total | Aprovados | Reprovados |
|---------|---------|---------|
| 3 | 3 | 0 |

---

## Conclusão

Os testes automatizados executados com Robot Framework e SeleniumLibrary validaram corretamente os limites mínimo e máximo do campo senha na tela de cadastro de usuários. Todos os cenários previstos pela modelagem apresentaram o comportamento esperado.