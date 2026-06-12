# Relatório de Teste de Interface de Usuário – Tabela de Decisão

## Informações Gerais

| Item | Valor |
|--------|--------|
| Projeto | NeyFinance |
| Tipo de Teste | Interface de Usuário |
| Ferramenta | Robot Framework + Selenium |
| Técnica Aplicada | Tabela de Decisão |
| Funcionalidade | Login |
| Data da Execução | DD/MM/AAAA |

---

## Objetivo

Validar o comportamento da tela de login utilizando a técnica de Tabela de Decisão, cobrindo todas as combinações possíveis entre usuário cadastrado e senha correta.

---

## Casos de Teste Executados

| Caso | Cenário | Resultado Esperado |
|--------|--------|--------|
| CT01 | Usuário válido + Senha válida | Login realizado |
| CT02 | Usuário válido + Senha inválida | Mensagem de erro |
| CT03 | Usuário inválido + Senha válida | Mensagem de erro |
| CT04 | Usuário inválido + Senha inválida | Mensagem de erro |

---

## Resultado da Execução

### Resumo

```text
Total de Testes: 4
Aprovados: X
Reprovados: Y
```

(Substituir pelos resultados reais obtidos.)

---

## Evidências

### Execução do Robot Framework

> Inserir print da execução no terminal.

---

### Report.html

> Inserir print do report.html gerado pelo Robot Framework.

---

### Log.html

> Inserir print do log.html gerado pelo Robot Framework.

---

## Evidência de Falha

### Exemplo de Falha

```text
CT02 - Usuário válido + senha inválida

Resultado Esperado:
Exibir mensagem de erro.

Resultado Obtido:
Sistema permitiu acesso indevidamente.
```

---

### Evidências da Falha

#### Screenshot

> Inserir captura de tela da falha.

#### Log do Robot Framework

```text
AssertionError: Expected error message not displayed.
```

#### Report

> Inserir trecho ou print do report.html destacando a falha.

---

## Ambiente de Teste

| Item | Valor |
|--------|--------|
| Navegador | Google Chrome |
| Framework | Robot Framework |
| Biblioteca | SeleniumLibrary |
| Sistema Operacional | Windows |

---

## Arquivo Executado

```text
teste-ui/login-tabela-decisao.robot
```

---

## Conclusão

O teste foi executado utilizando a técnica de Tabela de Decisão para validar todas as combinações relevantes de autenticação da tela de login. As evidências coletadas permitem rastrear facilmente falhas e confirmar o comportamento esperado da aplicação.