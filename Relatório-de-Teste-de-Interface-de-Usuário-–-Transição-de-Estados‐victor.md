# Relatório de Teste de Interface de Usuário – Transição de Estados

## Informações Gerais

| Item | Valor |
|--------|--------|
| Projeto | NeyFinance |
| Tipo de Teste | Interface Web |
| Ferramenta | Robot Framework |
| Biblioteca | SeleniumLibrary |
| Técnica Aplicada | Transição de Estados |
| Funcionalidade Testada | Login e Logout |
| Data de Execução | DD/MM/AAAA |

---

# Objetivo

Validar as mudanças de estado da aplicação durante o processo de autenticação do usuário.

---

# Estados Avaliados

```text
Deslogado
↓
Logado
↓
Deslogado

Deslogado
↓
Erro de Autenticação
↓
Logado
```

---

# Casos de Teste Executados

| Caso | Descrição | Estado Esperado |
|--------|--------|--------|
| CT01 | Login válido | Logado |
| CT02 | Senha incorreta | Erro de Autenticação |
| CT03 | Usuário inexistente | Erro de Autenticação |
| CT04 | Recuperação após erro | Logado |
| CT05 | Logout | Deslogado |

---

# Resultado da Execução

## Resumo

```text
Total de Testes: 5
Aprovados: X
Reprovados: Y
```

(Substituir pelos resultados reais obtidos.)

---

# Evidências da Execução

## Arquivo Executado

```text
teste-ui/login-transicao-estados.robot
```

---

## Comando Utilizado

```bash
robot teste-ui/login-transicao-estados.robot
```

---

## Evidência do Terminal

> Inserir captura da execução do Robot Framework.

---

## Evidência do Report

> Inserir captura do report.html.

---

## Evidência do Log

> Inserir captura do log.html.

---

# Arquivos Gerados

| Arquivo | Descrição |
|----------|----------|
| report.html | Resumo executivo da execução |
| log.html | Log detalhado dos testes |
| output.xml | Resultado bruto da execução |

---

# Links para Evidências

| Arquivo | Link |
|----------|----------|
| report.html | INSERIR_LINK |
| log.html | INSERIR_LINK |
| output.xml | INSERIR_LINK |

---

# Evidência de Falha (Quando Aplicável)

## Exemplo

### CT02 – Senha incorreta

**Resultado Esperado**

```text
Sistema deve permanecer na tela de login.
```

**Resultado Obtido**

```text
Sistema redirecionou o usuário para uma área autenticada.
```

**Status**

```text
FALHA
```

### Evidências

- Print da tela após execução.
- Captura do report.html.
- Captura do log.html.
- Trecho do erro registrado pelo Robot Framework.

Exemplo:

```text
AssertionError:
Location should have contained 'login'
but was 'dashboard'
```

---

# Ambiente de Teste

| Item | Valor |
|--------|--------|
| Navegador | Google Chrome |
| Sistema Operacional | Windows |
| Framework | Robot Framework |
| Biblioteca | SeleniumLibrary |

---

# Conclusão

O teste baseado na técnica de Transição de Estados validou as mudanças entre os estados Deslogado, Logado e Erro de Autenticação. As evidências anexadas permitem rastrear e reproduzir eventuais falhas identificadas durante a execução.