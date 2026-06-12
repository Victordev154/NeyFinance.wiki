# Relatório de Teste de API – Login de Usuário

## Informações Gerais

| Item | Valor |
|--------|--------|
| Projeto | NeyFinance |
| Tipo de Teste | API |
| Ferramenta | Postman |
| Endpoint | POST /usuarios/login |
| Data da Execução | 12/06/2026 |

## Objetivo

Validar o comportamento do endpoint de autenticação de usuários da API.

## Casos de Teste Executados

| Caso de Teste | Descrição | Resultado Esperado | Resultado Obtido | Status |
|--------------|------------|-------------------|------------------|---------|
| CT01 | Login válido | Retornar token JWT | Token retornado | Aprovado |
| CT02 | Login sem usuário | Retornar erro de validação | Erro retornado | Aprovado |
| CT03 | Login sem senha | Retornar erro de validação | Erro retornado | Aprovado |
| CT04 | Credenciais inválidas | Retornar acesso negado | Acesso negado | Aprovado |

## Evidências

### CT01 – Login válido

**Request**

```json
{
  "login": "joao@teste.com",
  "senha": "123456"
}
```

**Response**

```json
{
  "token": "eyJhbGciOiJIUzI1NiJ9..."
}
```

**Status Code:** 200

---

### CT04 – Credenciais inválidas

**Request**

```json
{
  "login": "joao@teste.com",
  "senha": "senhaErrada"
}
```

**Response**

```json
{
  "mensagem": "Usuário ou senha inválidos"
}
```

**Status Code:** 401

## Conclusão

Os testes executados no endpoint de login apresentaram comportamento compatível com as regras de autenticação definidas para a API.
