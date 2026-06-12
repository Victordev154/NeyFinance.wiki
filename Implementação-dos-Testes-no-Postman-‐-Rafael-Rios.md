# Implementação dos Testes no Postman

## Objetivo

Validar automaticamente o comportamento dos endpoints da API NeyFinance utilizando o Postman.

---

## Ferramenta Utilizada

- Postman
- JavaScript (Scripts de Teste)
- Collection Runner

---

## Endpoint Testado

### POST /auth/login

---

## Configuração da Requisição

### Método

```http
POST /auth/login
```

### Body

```json
{
  "email": "usuario@email.com",
  "senha": "123456"
}
```

---

## Scripts de Teste

Os scripts de teste utilizados encontram-se no arquivo:

- `postman-tests/login-tests.js`

Ou:

- [Arquivo de Scripts](https://github.com/Victordev154/NeyFinance/tree/main/postman-test)

---

## Casos de Teste Implementados

| ID | Caso de Teste |
|----|--------------|
| CT001 | Login com credenciais válidas |
| CT002 | Verificar retorno do token |
| CT003 | Verificar status HTTP 200 |
| CT004 | Verificar tempo de resposta |

---

## Evidências

Os testes foram executados utilizando o Collection Runner do Postman e todos os cenários previstos foram validados.

---

## Resultado Esperado

Todos os testes devem ser aprovados, garantindo o correto funcionamento do endpoint de autenticação.