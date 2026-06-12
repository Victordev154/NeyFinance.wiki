# Relatório de Teste de Interface de Usuário – Análise de Valor Limite

## Informações Gerais

| Item | Valor |
|--------|--------|
| Projeto | NeyFinance |
| Tipo de Teste | Interface Web |
| Ferramenta | Robot Framework |
| Biblioteca | SeleniumLibrary |
| Técnica Aplicada | Análise de Valor Limite |
| Funcionalidade Testada | Cadastro de Usuário |
| Campo Avaliado | Senha |
| Data da Execução | DD/MM/AAAA |

---

# Objetivo

Validar os limites mínimo e máximo aceitos para o campo senha durante o cadastro de usuários.

---

# Casos de Teste Executados

| Caso | Tamanho da Senha | Resultado Esperado |
|--------|--------|--------|
| CT01 | 7 caracteres | Rejeitar cadastro |
| CT02 | 8 caracteres | Aceitar cadastro |
| CT03 | 9 caracteres | Aceitar cadastro |
| CT04 | 19 caracteres | Aceitar cadastro |
| CT05 | 20 caracteres | Aceitar cadastro |
| CT06 | 21 caracteres | Rejeitar cadastro |

---

# Resultado da Execução

## Resumo

```text
Total de Testes: 6
Aprovados: X
Reprovados: Y
```

(Substituir pelos resultados reais.)

---

# Ambiente de Teste

| Item | Valor |
|--------|--------|
| Navegador | Google Chrome |
| Framework | Robot Framework |
| Biblioteca | SeleniumLibrary |
| Sistema Operacional | Windows |
| URL Testada | http://localhost:5500/cadastro.html |

---

# Arquivo Executado

```text
teste-ui/cadastro-valor-limite-senha.robot
```

---

# Comando Utilizado

```bash
robot teste-ui/cadastro-valor-limite-senha.robot
```

---

# Evidências da Execução

## Execução no Terminal

> Inserir print da execução realizada no terminal.

---

## Evidência do Report

> Inserir print do arquivo report.html.

---

## Evidência do Log

> Inserir print do arquivo log.html.

---

# Arquivos Gerados pelo Robot Framework

| Arquivo | Descrição | Link |
|----------|----------|----------|
| report.html | Resumo da execução | INSERIR_LINK |
| log.html | Log detalhado | INSERIR_LINK |
| output.xml | Resultado bruto | INSERIR_LINK |

---

# Evidência de Falha

## Exemplo de Falha

### CT06 – Senha acima do limite máximo

**Entrada**

```text
Senha com 21 caracteres
```

**Resultado Esperado**

```text
Sistema deve exibir "Senha inválida"
```

**Resultado Obtido**

```text
Cadastro realizado com sucesso
```

**Status**

```text
FALHA
```

---

## Evidências Coletadas

### Screenshot da Tela

> Inserir print da aplicação após a execução.

### Log do Robot Framework

```text
AssertionError:
Expected 'Senha invalida'
but found 'Cadastro realizado com sucesso'
```

### Report da Execução

> Inserir print destacando a falha encontrada.

---

# Critérios de Aceitação

- Senhas entre 8 e 20 caracteres devem ser aceitas.
- Senhas abaixo de 8 caracteres devem ser rejeitadas.
- Senhas acima de 20 caracteres devem ser rejeitadas.

---

# Conclusão

O teste baseado em Análise de Valor Limite avaliou os comportamentos do sistema nos limites inferior e superior do campo senha. As evidências anexadas permitem rastrear falhas, validar correções e comprovar os resultados obtidos durante a execução automatizada.