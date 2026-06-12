# Modelagem de Teste de API - Particionamento de Equivalência

## Técnica Utilizada

### Particionamento de Equivalência

A técnica de Particionamento de Equivalência consiste em dividir os dados de entrada em classes válidas e inválidas, reduzindo a quantidade de testes necessários sem comprometer a cobertura dos cenários.

---

## Endpoint Testado

### POST /auth/login

Responsável pela autenticação dos usuários do sistema.

---

## Classes de Equivalência

| Classe | Tipo | Descrição |
|----------|----------|-------------|
| CE01 | Válida | E-mail e senha corretos |
| CE02 | Inválida | E-mail inexistente |
| CE03 | Inválida | Senha incorreta |
| CE04 | Inválida | E-mail não informado |
| CE05 | Inválida | Senha não informada |
| CE06 | Inválida | E-mail em formato inválido |

---

## Casos de Teste Derivados

| ID | Classe | Entrada | Resultado Esperado |
|----|---------|----------|-------------------|
| CT001 | CE01 | E-mail e senha válidos | Status 200 |
| CT002 | CE02 | E-mail inexistente | Status 401 |
| CT003 | CE03 | Senha incorreta | Status 401 |
| CT004 | CE04 | E-mail vazio | Status 400 |
| CT005 | CE05 | Senha vazia | Status 400 |
| CT006 | CE06 | E-mail sem formato válido | Status 400 |

---

## Justificativa

A utilização do Particionamento de Equivalência permite representar diferentes grupos de entrada por meio de poucos casos de teste, reduzindo o esforço de execução e mantendo a cobertura funcional do endpoint.

---

## Resultado Esperado

Todos os cenários válidos devem permitir a autenticação do usuário. Os cenários inválidos devem retornar mensagens de erro adequadas e códigos HTTP compatíveis com a falha identificada.