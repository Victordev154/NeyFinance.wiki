# Relatório de Execução dos Testes de API

## Informações Gerais

| Item | Valor |
|--------|--------|
| Projeto | NeyFinance |
| Ferramenta | Postman |
| Data da Execução | DD/MM/AAAA |
| Responsável | Nome do Integrante |

---

## Resumo da Execução

| Caso de Teste | Cenário | Resultado |
|--------------|----------|------------|
| CT01 | Login válido | Aprovado |
| CT02 | E-mail inválido | Aprovado |
| CT03 | Usuário inexistente | Aprovado |
| CT04 | E-mail vazio | Aprovado |
| CT05 | Senha incorreta | Aprovado |
| CT06 | Senha vazia | Aprovado |

---

## Evidências

### CT01 - Login Válido

**Resultado Esperado:** Status 200 e retorno de token.

**Resultado Obtido:** Status 200 e token retornado.

---

### CT05 - Senha Incorreta

**Resultado Esperado:** Status 401.

**Resultado Obtido:** Status 401.

---

## Falhas Encontradas

### Exemplo de Falha

**Caso de Teste:** CT04

**Resultado Esperado:** Status 400.

**Resultado Obtido:** Status 500.

**Descrição da Falha:**
O sistema não tratou corretamente a ausência do campo e-mail, retornando erro interno do servidor.


---

## Conclusão

Os testes executados permitiram validar o comportamento do endpoint de login. Os cenários aprovados apresentaram os resultados esperados e as falhas identificadas foram registradas para correção.