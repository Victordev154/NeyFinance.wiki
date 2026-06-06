## Tabela de Decisão — Testes NeyFinance

| ID | Caso de Teste | Pré-condição | Entrada | Resultado Esperado | Status |
|---|---|---|---|---|---|
| TC-01 | Login deve retornar token JWT | Usuário cadastrado no banco | `login: joao@teste.com`, `senha: 123456` | HTTP 200 + token JWT | ✅ PASS |
| TC-02 | Cadastrar lançamento de receita | Usuário autenticado (token válido) | `usuarioId, descricao, valor, tipo=RECEITA, categoria, data` | HTTP 200 + dados do lançamento | ⏳ Em ajuste |
| TC-03 | Listar lançamentos do usuário | Usuário com lançamentos cadastrados | `GET /lancamentos/usuario/{id}` | HTTP 200 + lista não vazia | ⏳ Em ajuste |
| TC-04 | Excluir lançamento | Lançamento existente no banco | `DELETE /lancamentos/{id}` | HTTP 204 | ⏳ Em ajuste |
| TC-05 | Requisição sem token retorna 403 | Backend no ar | POST sem header `Authorization` | HTTP 403 | ✅ PASS |