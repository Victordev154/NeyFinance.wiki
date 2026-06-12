# Modelagem de Teste de API – Cadastro de Usuário

## Técnica Utilizada

Grafo de Causa e Efeito

## Endpoint Testado

POST /usuarios

## Objetivo

Validar as regras de cadastro de usuários da API NeyFinance.

## Causas

| Código | Condição |
|----------|----------|
| C1 | Nome informado |
| C2 | Email válido |
| C3 | Senha com mínimo de 6 caracteres |

## Efeitos

| Código | Resultado |
|----------|-----------|
| E1 | Usuário cadastrado com sucesso |
| E2 | Erro de validação |

## Relação Causa e Efeito

E1 ocorre somente quando:

- C1 = verdadeiro
- C2 = verdadeiro
- C3 = verdadeiro

Caso qualquer condição seja falsa:

- E2 = verdadeiro

## Casos de Teste Derivados

| Caso | Nome | Email | Senha | Resultado Esperado |
|--------|--------|--------|--------|-------------------|
| CT01 | Válido | Válido | Válida | Cadastro realizado |
| CT02 | Vazio | Válido | Válida | Erro de validação |
| CT03 | Válido | Inválido | Válida | Erro de validação |
| CT04 | Válido | Válido | Curta | Erro de validação |

### CT01 - Cadastro válido

```json
{
  "nome": "João Silva",
  "email": "joao@teste.com",
  "senha": "123456"
}