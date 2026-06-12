# Relatório de Testes da API — Cadastro de Usuário

## Informações Gerais

- **Projeto:** NeyFinance
- **Ferramenta Utilizada:** Postman
- **Data da Execução:** 12/06/2026
- **Responsável:** Luiz Filipe
- **Endpoint Testado:** POST /usuarios

---

## Objetivo

Validar o funcionamento do endpoint de cadastro de usuários da API NeyFinance, verificando o comportamento esperado para cenários válidos e inválidos conforme a Tabela de Decisão modelada.

---

## Ambiente de Testes

| Item | Valor |
|---|---|
| Ferramenta | Postman |
| Ambiente | Local (localhost) |
| Base URL | http://localhost:8080 |
| Data de execução | 12/06/2026 |

---

## Casos de Teste Executados

| ID | Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
|---|---|---|---|---|
| CT01 | Cadastro com dados válidos | 200 OK | 200 OK | ✅ Aprovado |
| CT02 | Nome vazio | 400 Bad Request | 400 Bad Request | ✅ Aprovado |
| CT03 | Login inválido (sem @) | 400 Bad Request | 400 Bad Request | ✅ Aprovado |
| CT04 | Senha vazia | 400 Bad Request | 400 Bad Request | ✅ Aprovado |

---

## Evidências dos Testes

### CT01 — Cadastro com dados válidos

**Requisição**
```json
{
  "nome": "Luiz Filipe",
  "login": "luizfilipe@email.com",
  "senha": "123456"
}
```

**Resposta**
```json
{
  "id": 1,
  "nome": "Luiz Filipe"
}
```

**Status HTTP:** `200 OK`

---

### CT02 — Nome vazio

**Requisição**
```json
{
  "nome": "",
  "login": "luizfilipe@email.com",
  "senha": "123456"
}
```

**Resposta**
```json
{
  "timestamp": "2026-06-12T10:15:30Z",
  "status": 400,
  "error": "Bad Request",
  "message": "Nome é obrigatório"
}
```

**Status HTTP:** `400 Bad Request`

---

### CT03 — Login inválido (sem @)

**Requisição**
```json
{
  "nome": "Luiz Filipe",
  "login": "luizfilipeemail.com",
  "senha": "123456"
}
```

**Resposta**
```json
{
  "timestamp": "2026-06-12T10:15:30Z",
  "status": 400,
  "error": "Bad Request",
  "message": "Login é obrigatório"
}
```

**Status HTTP:** `400 Bad Request`

---

### CT04 — Senha vazia

**Requisição**
```json
{
  "nome": "Luiz Filipe",
  "login": "luizfilipe@email.com",
  "senha": ""
}
```

**Resposta**
```json
{
  "timestamp": "2026-06-12T10:15:30Z",
  "status": 400,
  "error": "Bad Request",
  "message": "Senha é obrigatória"
}
```

**Status HTTP:** `400 Bad Request`

---

## Resumo da Execução

| Métrica | Quantidade |
|---|---|
| Total de Testes | 4 |
| Testes Aprovados | 4 |
| Testes Reprovados | 0 |
| Taxa de Sucesso | 100% |

---

## Conclusão

Os testes realizados no endpoint de cadastro demonstraram que a API responde corretamente aos cenários previstos na Tabela de Decisão, retornando códigos HTTP adequados para situações de sucesso e erro.

---

## Referências

- [Modelagem de Teste de API - Tabela de Decisão - Cadastro - Luiz Filipe](https://github.com/Victordev154/NeyFinance/wiki/Modelagem-de-Teste-de-API---Tabela-de-Decis%C3%A3o---Cadastro---Luiz-Filipe)
- [Documentação do Endpoint - Cadastro de Usuário - Luiz Filipe](https://github.com/Victordev154/NeyFinance/wiki/Documenta%C3%A7%C3%A3o-do-Endpoint---Cadastro-de-Usu%C3%A1rio---Luiz-Filipe)
- [Implementação dos Testes no Postman - Cadastro - Luiz Filipe](https://github.com/Victordev154/NeyFinance/wiki/Implementa%C3%A7%C3%A3o-dos-Testes-no-Postman---Cadastro---Luiz-Filipe)