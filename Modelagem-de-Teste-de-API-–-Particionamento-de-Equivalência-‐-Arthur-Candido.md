# Modelagem de Teste de API – Particionamento de Equivalência

## Objetivo

Validar o endpoint de login da API do sistema NeyFinance utilizando a técnica de Particionamento de Equivalência, verificando o comportamento da aplicação para entradas válidas e inválidas.

## Endpoint

**POST** `/api/auth/login`

## Parâmetros de Entrada

| Parâmetro | Tipo | Obrigatório |
|-----------|------|-------------|
| email | String | Sim |
| password | String | Sim |

## Classes de Equivalência

### E-mail

| Classe | Descrição | Tipo |
|----------|------------|------|
| CE1 | E-mail válido cadastrado | Válida |
| CE2 | E-mail com formato inválido | Inválida |
| CE3 | E-mail não cadastrado | Inválida |
| CE4 | Campo vazio | Inválida |

### Senha

| Classe | Descrição | Tipo |
|----------|------------|------|
| CE5 | Senha correta | Válida |
| CE6 | Senha incorreta | Inválida |
| CE7 | Campo vazio | Inválida |

## Casos de Teste

| ID | E-mail | Senha | Resultado Esperado |
|----|---------|--------|-------------------|
| CT01 | Usuário cadastrado | Senha correta | Login realizado com sucesso (200) |
| CT02 | Formato inválido | Senha correta | Erro de validação (400) |
| CT03 | E-mail não cadastrado | Senha correta | Falha na autenticação (401) |
| CT04 | Campo vazio | Senha correta | Erro de validação (400) |
| CT05 | Usuário cadastrado | Senha incorreta | Falha na autenticação (401) |
| CT06 | Usuário cadastrado | Campo vazio | Erro de validação (400) |

## Critério de Aceitação

O endpoint deverá:

- Permitir login apenas com credenciais válidas.
- Retornar mensagem de erro para credenciais inválidas.
- Validar corretamente campos obrigatórios.
- Retornar os códigos HTTP esperados para cada cenário testado.

## Evidência

Os casos de teste modelados nesta página foram posteriormente implementados e executados utilizando o Postman.