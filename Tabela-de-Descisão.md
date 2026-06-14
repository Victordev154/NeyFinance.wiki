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
| Usuário cadastrado | Sim | Sim | Não | Tanto Faz |
| Senha correta | Sim | Não | Tanto Faz | Tanto Faz |
| Token enviado | Tanto Faz | Tanto Faz | Sim | Não |
| Permitir autenticação | Sim | Não | Não | Não |
| Retornar token JWT | Sim | Não | Não | Não |
| Permitir acesso ao recurso | Não | Não | Sim | Não |
| Retornar erro | Não | Sim | Não | Sim |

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