# Relatório de Teste de API – Validação de Contrato

## Informações Gerais

| Item | Valor |
|--------|--------|
| Projeto | NeyFinance |
| Ferramenta | Postman |
| Tipo de Teste | API |
| Técnica Aplicada | Validação de Contrato |
| Endpoint Testado | GET /api/usuarios/1 |
| Data da Execução | DD/MM/AAAA |

---

## Objetivo

Verificar se a API retorna a estrutura de dados esperada para o endpoint de consulta de usuário, garantindo compatibilidade com os consumidores da API.

---

## Casos de Teste Executados

| ID | Descrição | Resultado Esperado |
|------|------------|-------------------|
| CT01 | Validar Status Code | 200 OK |
| CT02 | Validar formato JSON | Resposta em JSON |
| CT03 | Validar campo id | Campo presente |
| CT04 | Validar campo nome | Campo presente |
| CT05 | Validar campo email | Campo presente |
| CT06 | Validar formato do email | Deve conter @ |

---

## Scripts Executados

```javascript
pm.test("Status Code deve ser 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Resposta deve ser JSON", function () {
    pm.response.to.be.json;
});

const response = pm.response.json();

pm.test("Campo id deve existir", function () {
    pm.expect(response).to.have.property("id");
});

pm.test("Campo nome deve existir", function () {
    pm.expect(response).to.have.property("nome");
});

pm.test("Campo email deve existir", function () {
    pm.expect(response).to.have.property("email");
});
```

---

## Resultado da Execução

### Exemplo de Execução com Sucesso

```text
Total de Testes: 6
Aprovados: 6
Reprovados: 0
```

---

## Evidências

### Requisição

> Inserir print da execução no Postman.

### Response Body

> Inserir print do JSON retornado.

### Aba Test Results

> Inserir print dos testes aprovados.

---

## Evidência de Falha (Caso Ocorra)

### Exemplo

```text
CT05 - Validar campo email
Resultado: FALHA
Motivo: Campo email não foi retornado pela API.
```

### Evidências da Falha

- Print da resposta da API.
- Print da aba Test Results.
- Trecho do erro apresentado pelo Postman.

Exemplo:

```text
AssertionError: expected response to have property 'email'
```

---

## Conclusão

O teste de Validação de Contrato verificou se a estrutura da resposta da API atende aos requisitos definidos. Em caso de alterações indevidas na resposta, os testes permitem identificar rapidamente incompatibilidades e regressões.