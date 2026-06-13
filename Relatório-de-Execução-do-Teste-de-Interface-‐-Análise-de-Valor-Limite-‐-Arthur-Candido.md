# Relatório de Execução do Teste de Interface - Análise de Valor Limite

## Informações da Execução

| Item | Valor |
|--------|--------|
| Projeto | NeyFinance |
| Ferramenta | Robot Framework + SeleniumLibrary |
| Técnica de Teste | Análise de Valor Limite |
| Funcionalidade | Cadastro de Usuário |
| Data da Execução | DD/MM/AAAA |

---

## Resumo dos Resultados

| Caso de Teste | Cenário | Resultado |
|---------------|----------|------------|
| CT01 | Senha com 7 caracteres | Aprovado |
| CT02 | Senha com 8 caracteres | Aprovado |
| CT03 | Senha com 9 caracteres | Aprovado |

---

## Evidências

### CT01 - Senha abaixo do limite

**Entrada**
- Senha: 1234567

**Resultado Esperado**
- Sistema rejeita o cadastro.
- Mensagem informando que a senha deve possuir no mínimo 8 caracteres.

**Resultado Obtido**
- Cadastro bloqueado corretamente.
- Mensagem de validação exibida.

**Status:** PASS

---

### CT02 - Senha no limite mínimo

**Entrada**
- Senha: 12345678

**Resultado Esperado**
- Cadastro realizado com sucesso.

**Resultado Obtido**
- Cadastro concluído normalmente.

**Status:** PASS

---

### CT03 - Senha acima do limite

**Entrada**
- Senha: 123456789

**Resultado Esperado**
- Cadastro realizado com sucesso.

**Resultado Obtido**
- Cadastro concluído normalmente.

**Status:** PASS

---

## Falhas Encontradas

Nenhuma falha identificada durante a execução dos testes.

---

## Conclusão

Os testes executados validaram corretamente os limites definidos para o campo senha. O sistema apresentou comportamento compatível com as regras de negócio especificadas.