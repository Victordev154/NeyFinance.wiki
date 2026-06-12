# Relatório de Testes da API — Delete de Usuário

## Informações Gerais

- **Projeto:** NeyFinance
- **Ferramenta Utilizada:** Postman
- **Data da Execução:** 12/06/2026
- **Responsável:** Luiz Filipe
- **Endpoint Testado:** DELETE /usuarios/{id}

---

## Objetivo

Validar o funcionamento do endpoint de exclusão de usuários da API NeyFinance, verificando o comportamento esperado para os diferentes cenários definidos no Particionamento de Equivalência.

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
| CT01 | ID válido com autenticação | 204 No Content | 204 No Content | ✅ Aprovado |
| CT02 | ID inexistente | 404 Not Found | 500 Internal Server Error | ❌ Reprovado |
| CT03 | ID inválido (texto) | 400 Bad Request | 400 Bad Request | ✅ Aprovado |
| CT04 | Sem autenticação | 403 Forbidden | 403 Forbidden | ✅ Aprovado |

---

## Evidências dos Testes

### CT01 — ID válido com autenticação

**Requisição**
DELETE http://localhost:8080/usuarios/1
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
**Resposta**

Sem corpo na resposta.

**Status HTTP:** `204 No Content`

---

### CT02 — ID inexistente

**Requisição**
DELETE http://localhost:8080/usuarios/99999
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
**Resposta**
```json
{
  "timestamp": "2026-06-12T10:20:00Z",
  "status": 500,
  "error": "Internal Server Error",
  "message": "No class com.example.demo.Entity.Usuario.Usuario entity with id 99999"
}
```

**Status HTTP:** `500 Internal Server Error`

**Observação:** O resultado esperado era `404 Not Found`, porém a API retornou `500 Internal Server Error` pois não há tratamento de erro implementado para ID inexistente. Isso indica uma oportunidade de melhoria no back-end.

---

### CT03 — ID inválido (texto)

**Requisição**
DELETE http://localhost:8080/usuarios/abc
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
**Resposta**
```json
{
  "timestamp": "2026-06-12T10:21:00Z",
  "status": 400,
  "error": "Bad Request",
  "message": "Failed to convert value of type String to Long"
}
```

**Status HTTP:** `400 Bad Request`

---

### CT04 — Sem autenticação

**Requisição**
**Resposta**
```json
{
  "timestamp": "2026-06-12T10:21:00Z",
  "status": 400,
  "error": "Bad Request",
  "message": "Failed to convert value of type String to Long"
}
```

**Status HTTP:** `400 Bad Request`

---

### CT04 — Sem autenticação

**Requisição**
DELETE http://localhost:8080/usuarios/1

**Resposta**
```json
{
  "timestamp": "2026-06-12T10:22:00Z",
  "status": 403,
  "error": "Forbidden",
  "message": "Access Denied"
}
```

**Status HTTP:** `403 Forbidden`

---

## Resumo da Execução

| Métrica | Quantidade |
|---|---|
| Total de Testes | 4 |
| Testes Aprovados | 3 |
| Testes Reprovados | 1 |
| Taxa de Sucesso | 75% |

---

## Conclusão

Os testes realizados no endpoint de exclusão demonstraram que a API responde corretamente para a maioria dos cenários. Foi identificada uma falha no tratamento de ID inexistente, onde a API retorna `500 Internal Server Error` em vez de `404 Not Found`. Os demais cenários apresentaram comportamento esperado.

---

## Referências

- [Modelagem de Teste de API - Particionamento de Equivalência - Delete - Luiz Filipe](https://github.com/Victordev154/NeyFinance/wiki/Modelagem-de-Teste-de-API---Particionamento-de-Equival%C3%AAncia---Delete---Luiz-Filipe)
- [Documentação do Endpoint - Delete de Usuário - Luiz Filipe](https://github.com/Victordev154/NeyFinance/wiki/Documenta%C3%A7%C3%A3o-do-Endpoint---Delete-de-Usu%C3%A1rio---Luiz-Filipe)
