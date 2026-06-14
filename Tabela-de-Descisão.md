# Tabela de Decisão — Autenticação e Acesso ao NeyFinance

## Condições

| Condição | Descrição |
|-----------|-----------|
| C1 | Usuário cadastrado |
| C2 | Senha correta |
| C3 | Token enviado |

## Ações

| Ação | Descrição |
|--------|--------|
| A1 | Permitir autenticação |
| A2 | Retornar token JWT |
| A3 | Permitir acesso ao recurso |
| A4 | Retornar erro de autenticação/autorização |

---

## Tabela de Decisão

| Condições / Regras | R1 | R2 | R3 | R4 |
|-------------------|----|----|----|----|
| C1 – Usuário cadastrado | S | S | N | - |
| C2 – Senha correta | S | N | - | - |
| C3 – Token enviado | - | - | S | N |
| **Ações** | | | | |
| A1 – Permitir autenticação | X | - | - | - |
| A2 – Retornar token JWT | X | - | - | - |
| A3 – Permitir acesso ao recurso | - | - | X | - |
| A4 – Retornar erro | - | X | - | X |

---

## Casos de Teste Derivados

| Caso de Teste | Regra | Resultado Esperado |
|--------------|--------|-------------------|
| CT01 | R1 | Login realizado com sucesso e retorno de token JWT |
| CT02 | R2 | Falha de autenticação (credenciais inválidas) |
| CT03 | R3 | Acesso autorizado ao recurso protegido |
| CT04 | R4 | Retorno HTTP 403 por ausência de token |

---

### Legenda

- **S** = Sim
- **N** = Não
- **-** = Tanto Faz
- **X** = Ação executada