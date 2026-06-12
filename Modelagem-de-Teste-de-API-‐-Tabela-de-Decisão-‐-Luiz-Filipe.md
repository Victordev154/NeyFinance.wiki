# Modelagem de Teste de API — Tabela de Decisão

## Endpoint
POST /usuarios

## Descrição
Endpoint responsável pelo cadastro de novos usuários no sistema NeyFinance.

## Tabela de Decisão — Campos de Cadastro

| Condição / Regra | CT01 | CT02 | CT03 | CT04 |
|---|---|---|---|---|
| Nome preenchido | S | N | S | S |
| Login em formato de e-mail válido | S | S | N | S |
| Senha preenchida | S | S | S | N |
| **Resultado esperado** | **200 OK** | **400 Bad Request** | **400 Bad Request** | **400 Bad Request** |

## Casos de Teste Derivados

### CT01 — Todos os dados válidos
```json
{
  "nome": "Luiz Filipe",
  "login": "luizfilipe@email.com",
  "senha": "123456"
}
```
**Resultado esperado:** 200 OK — usuário cadastrado com sucesso

---

### CT02 — Nome vazio
```json
{
  "nome": "",
  "login": "luizfilipe@email.com",
  "senha": "123456"
}
```
**Resultado esperado:** 400 Bad Request

---

### CT03 — Login inválido (sem @)
```json
{
  "nome": "Luiz Filipe",
  "login": "luizfilipeemail.com",
  "senha": "123456"
}
```
**Resultado esperado:** 400 Bad Request

---

### CT04 — Senha vazia
```json
{
  "nome": "Luiz Filipe",
  "login": "luizfilipe@email.com",
  "senha": ""
}
```
**Resultado esperado:** 400 Bad Request