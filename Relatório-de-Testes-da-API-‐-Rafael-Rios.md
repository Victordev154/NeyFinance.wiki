# Relatório de Testes da API

## Informações Gerais

- **Projeto:** NeyFinance
- **Ferramenta Utilizada:** Postman
- **Data da Execução:** 12/06/2026
- **Responsável:** Equipe NeyFinance

---

## Objetivo

Validar o funcionamento do endpoint de autenticação da API, verificando o comportamento esperado para cenários válidos e inválidos.

---

## Endpoint Testado

### POST /auth/login

Responsável pela autenticação dos usuários no sistema.

---

## Casos de Teste Executados

| ID | Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
|----|---------------|-------------------|------------------|--------|
| CT001 | Login com credenciais válidas | Status 200 e retorno do token | Status 200 e token retornado | ✅ Aprovado |
| CT002 | Login com senha inválida | Status 401 | Status 401 | ✅ Aprovado |
| CT003 | Login sem senha | Status 400 | Status 400 | ✅ Aprovado |

---

## Evidências dos Testes

### CT001 - Login com credenciais válidas

**Requisição**

```json
{
  "email": "usuario@email.com",
  "senha": "123456"
}
```

**Resposta**

```json
{
  "token": "jwt_token_exemplo"
}
```

**Status HTTP:** `200 OK`

---

### CT002 - Login com senha inválida

**Requisição**

```json
{
  "email": "usuario@email.com",
  "senha": "senha_errada"
}
```

**Resposta**

```json
{
  "message": "Credenciais inválidas"
}
```

**Status HTTP:** `401 Unauthorized`

---

### CT003 - Login sem senha

**Requisição**

```json
{
  "email": "usuario@email.com"
}
```

**Resposta**

```json
{
  "message": "Senha obrigatória"
}
```

**Status HTTP:** `400 Bad Request`

---

## Resumo da Execução

| Métrica | Quantidade |
|----------|------------|
| Total de Testes | 3 |
| Testes Aprovados | 3 |
| Testes Reprovados | 0 |
| Taxa de Sucesso | 100% |

---

## Conclusão

Os testes realizados no endpoint de autenticação demonstraram que a API responde corretamente aos cenários previstos, retornando códigos HTTP adequados e mensagens compatíveis com os requisitos definidos para o sistema.

---

## Referências

- Página de Modelagem de Testes da API
- Página de Documentação do Endpoint
- Página de Implementação dos Testes no Postman
- Arquivo `postman-test/login-tests.js`