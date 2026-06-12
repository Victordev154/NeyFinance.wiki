# Relatório de Teste de Interface do Usuário

## Informações Gerais

- **Projeto:** NeyFinance
- **Funcionalidade Testada:** Tela de Cadastro de Usuário
- **Técnica Aplicada:** Análise de Valor Limite
- **Data da Execução:** 12/06/2026
- **Responsável:** Equipe NeyFinance

---

## Objetivo

Validar o comportamento do campo **Senha** na tela de cadastro de usuários, verificando se os limites mínimo e máximo definidos pela regra de negócio são respeitados.

---

## Regra de Negócio Testada

A senha deve possuir no mínimo **6 caracteres** e no máximo **20 caracteres**.

---

## Casos de Teste Executados

| ID | Cenário | Valor Testado | Resultado Esperado | Resultado Obtido | Status |
|----|----------|--------------|-------------------|------------------|--------|
| CT001 | Senha com 5 caracteres | 12345 | Exibir erro | Erro exibido | ✅ Aprovado |
| CT002 | Senha com 6 caracteres | 123456 | Permitir cadastro | Cadastro realizado | ✅ Aprovado |
| CT003 | Senha com 7 caracteres | 1234567 | Permitir cadastro | Cadastro realizado | ✅ Aprovado |
| CT004 | Senha com 19 caracteres | 1234567890123456789 | Permitir cadastro | Cadastro realizado | ✅ Aprovado |
| CT005 | Senha com 20 caracteres | 12345678901234567890 | Permitir cadastro | Cadastro realizado | ✅ Aprovado |
| CT006 | Senha com 21 caracteres | 123456789012345678901 | Exibir erro | Erro exibido | ✅ Aprovado |

---

## Evidências dos Testes

### CT001 - Senha com 5 caracteres

**Entrada**

```text
12345
```

**Resultado Obtido**

```text
A senha deve possuir no mínimo 6 caracteres.
```

---

### CT002 - Senha com 6 caracteres

**Entrada**

```text
123456
```

**Resultado Obtido**

```text
Cadastro realizado com sucesso.
```

---

### CT006 - Senha com 21 caracteres

**Entrada**

```text
123456789012345678901
```

**Resultado Obtido**

```text
A senha deve possuir no máximo 20 caracteres.
```

---

## Resumo da Execução

| Métrica | Quantidade |
|----------|------------|
| Total de Testes | 6 |
| Testes Aprovados | 6 |
| Testes Reprovados | 0 |
| Taxa de Sucesso | 100% |

---

## Conclusão

Os testes executados demonstraram que a interface de cadastro de usuários respeita os limites definidos para o campo senha. Os valores abaixo do mínimo e acima do máximo foram corretamente rejeitados, enquanto os valores dentro dos limites foram aceitos pelo sistema.

---

## Referências

- Modelagem de Teste de Interface - Análise de Valor Limite
- Casos de Teste da Tela de Cadastro
- Evidências de Execução