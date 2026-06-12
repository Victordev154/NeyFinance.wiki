# Modelagem de Teste de API — Tabela de Decisão

## Endpoint
POST /usuarios

## Descrição
Endpoint responsável pelo cadastro de novos usuários no sistema NeyFinance.

## Tabela de Decisão — Validação dos Campos de Cadastro

| Condição / Regra | CT01 | CT02 | CT03 | CT04 |
|---|---|---|---|---|
| R1 — Nome preenchido | S | N | S | S |
| R2 — Login em formato de e-mail válido | S | S | N | S |
| R3 — Senha preenchida | S | S | S | N |
| **Resultado esperado** | **200 OK** | **400 Bad Request** | **400 Bad Request** | **400 Bad Request** |

## Casos de Teste Derivados da Tabela de Decisão

### CT01 — Todos os dados válidos

| Campo  | Valor                    |
|--------|--------------------------|
| nome   | Luiz Filipe              |
| login  | luizfilipe@email.com     |
| senha  | 123456                   |

**Resultado esperado:** 200 OK — usuário cadastrado com sucesso

---

### CT02 — Nome vazio

| Campo  | Valor                    |
|--------|--------------------------|
| nome   | (vazio)                  |
| login  | luizfilipe@email.com     |
| senha  | 123456                   |

**Resultado esperado:** 400 Bad Request

---

### CT03 — Login inválido (sem @)

| Campo  | Valor                    |
|--------|--------------------------|
| nome   | Luiz Filipe              |
| login  | luizfilipeemail.com      |
| senha  | 123456                   |

**Resultado esperado:** 400 Bad Request

---

### CT04 — Senha vazia

| Campo  | Valor                    |
|--------|--------------------------|
| nome   | Luiz Filipe              |
| login  | luizfilipe@email.com     |
| senha  | (vazio)                  |

**Resultado esperado:** 400 Bad Request