# Relatório de Teste de Interface Web - Validação do Campo Nome

## Informações Gerais

| Item | Valor |
|--------|--------|
| Projeto | NeyFinance |
| Funcionalidade Testada | Cadastro de Usuário |
| Campo Avaliado | Nome Completo |
| Técnica Aplicada | Análise de Valor Limite |
| Ferramenta | Robot Framework |
| Biblioteca | SeleniumLibrary |
| Navegador | Google Chrome |
| Data da Execução | 12/06/2026 |

---

## Objetivo

Validar o comportamento do campo **Nome Completo** na tela de cadastro de usuários, verificando o tratamento dos limites mínimo e máximo definidos pelas regras de negócio.

---

## Casos de Teste Executados

| ID | Cenário | Resultado Esperado | Resultado Obtido | Status |
|----|----------|-------------------|------------------|--------|
| CT01 | Nome com 2 caracteres | Exibir mensagem de erro | Mensagem exibida corretamente | ✅ Aprovado |
| CT02 | Nome com 3 caracteres | Cadastro realizado com sucesso | Cadastro realizado | ✅ Aprovado |
| CT03 | Nome com 4 caracteres | Cadastro realizado com sucesso | Cadastro realizado | ✅ Aprovado |
| CT04 | Nome com 101 caracteres | Exibir mensagem de erro | Mensagem exibida corretamente | ✅ Aprovado |

---

## Evidências dos Testes

### CT01 - Nome abaixo do limite mínimo

**Dados Informados**

```text
Nome: Jo
Email: jo@email.com
Senha: 123456
Confirmar Senha: 123456
```

**Resultado Obtido**

```text
Nome deve possuir no mínimo 3 caracteres.
```

---

### CT02 - Nome no limite mínimo

**Dados Informados**

```text
Nome: Ana
Email: ana@email.com
Senha: 123456
Confirmar Senha: 123456
```

**Resultado Obtido**

```text
Cadastro realizado com sucesso.
```

---

### CT03 - Nome acima do limite mínimo

**Dados Informados**

```text
Nome: João
Email: joao@email.com
Senha: 123456
Confirmar Senha: 123456
```

**Resultado Obtido**

```text
Cadastro realizado com sucesso.
```

---

### CT04 - Nome acima do limite máximo

**Dados Informados**

```text
Nome: AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA
Email: teste@email.com
Senha: 123456
Confirmar Senha: 123456
```

**Resultado Obtido**

```text
Nome excede o tamanho permitido.
```

---

## Arquivos de Evidência

Os seguintes arquivos foram gerados pelo Robot Framework durante a execução dos testes:

| Arquivo | Descrição |
|----------|------------|
| report.html | Resumo executivo da execução |
| log.html | Log detalhado da execução |
| output.xml | Resultado bruto da execução |

### Links dos Arquivos

- report.html
- log.html
- output.xml

> Substituir pelos links reais dos arquivos armazenados no GitHub.

---

## Comando Utilizado

```bash
robot testes-ui/cadastro-nome-valor-limite.robot
```

---

## Resumo dos Resultados

| Total | Aprovados | Reprovados |
|---------|---------|---------|
| 4 | 4 | 0 |

---

## Conclusão

Os testes automatizados executados com Robot Framework e SeleniumLibrary validaram corretamente os limites definidos para o campo Nome Completo na tela de cadastro de usuários. Os cenários abaixo do limite mínimo e acima do limite máximo foram rejeitados conforme esperado, enquanto os valores válidos foram aceitos pelo sistema.