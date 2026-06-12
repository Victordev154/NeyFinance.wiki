# Modelagem de Teste de API — Particionamento de Equivalência

## Endpoint
DELETE /usuarios/{id}

## Descrição
Endpoint responsável pela exclusão de um usuário cadastrado no sistema NeyFinance.

## Partições de Equivalência — Parâmetro ID

| Índice | Partição | Descrição | Resultado Esperado |
|---|---|---|---|
| P1 | ID válido | ID numérico de um usuário existente no banco | 204 No Content |
| P2 | ID inexistente | ID numérico válido mas não cadastrado no banco | 404 Not Found |
| P3 | ID inválido | ID não numérico ou vazio | 400 Bad Request |
| P4 | Sem autenticação | Requisição sem token JWT | 403 Forbidden |

## Casos de Teste

### CT01 — Partição P1: ID válido

**Resultado esperado:** 204 No Content — usuário excluído com sucesso

---

### CT02 — Partição P2: ID inexistente

**Resultado esperado:** 404 Not Found

---

### CT03 — Partição P3: ID inválido (texto no lugar do número)

**Resultado esperado:** 400 Bad Request

---

### CT04 — Partição P4: Sem autenticação

**Resultado esperado:** 403 Forbidden
