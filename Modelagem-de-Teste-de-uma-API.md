# Modelagem de Testes da API

## Objetivo

Validar o funcionamento dos endpoints da API do NeyFinance, garantindo que as operações sejam executadas corretamente, respeitando as regras de negócio, requisitos funcionais e critérios de qualidade definidos para o sistema.

---

## Estratégia de Testes

### Testes Funcionais
Verificar se os endpoints executam corretamente as operações previstas.

### Testes de Validação
Verificar campos obrigatórios, formatos de dados e restrições definidas pelas regras de negócio.

### Testes de Segurança
Validar autenticação e autorização de acesso aos recursos da API.

### Testes de Performance
Avaliar o tempo de resposta das requisições e a estabilidade da API.

---

## Endpoints Testados

| Endpoint | Método | Descrição |
|-----------|----------|-------------|
| /auth/login | POST | Realizar autenticação do usuário |
| /usuarios | POST | Cadastrar usuário |
| /usuarios | GET | Listar usuários |
| /usuarios/{id} | GET | Consultar usuário específico |
| /usuarios/{id} | PUT | Atualizar usuário |
| /usuarios/{id} | DELETE | Excluir usuário |

---

## Casos de Teste

| ID | Endpoint | Cenário | Resultado Esperado |
|----|-----------|----------|-------------------|
| CT001 | POST /auth/login | Login com credenciais válidas | Retornar status 200 e token de acesso |
| CT002 | POST /auth/login | Login com senha incorreta | Retornar status 401 |
| CT003 | POST /auth/login | Login sem informar senha | Retornar status 400 |
| CT004 | POST /usuarios | Cadastro com dados válidos | Retornar status 201 |
| CT005 | POST /usuarios | Cadastro sem e-mail | Retornar status 400 |
| CT006 | GET /usuarios | Consulta autenticada | Retornar status 200 |
| CT007 | GET /usuarios | Consulta sem autenticação | Retornar status 401 |
| CT008 | GET /usuarios/{id} | Consulta de usuário existente | Retornar status 200 |
| CT009 | GET /usuarios/{id} | Consulta de usuário inexistente | Retornar status 404 |
| CT010 | PUT /usuarios/{id} | Atualização com dados válidos | Retornar status 200 |
| CT011 | PUT /usuarios/{id} | Atualização de usuário inexistente | Retornar status 404 |
| CT012 | DELETE /usuarios/{id} | Exclusão de usuário existente | Retornar status 200 |
| CT013 | DELETE /usuarios/{id} | Exclusão de usuário inexistente | Retornar status 404 |

---

## Massa de Dados

Exemplo de dados utilizados durante os testes:

```json
{
  "nome": "Usuário Teste",
  "email": "teste@neyfinance.com",
  "senha": "123456"
}
```

---

## Critérios de Aprovação

- Todos os endpoints devem retornar os códigos HTTP esperados.
- As regras de negócio devem ser respeitadas.
- Não devem ocorrer erros internos (HTTP 500).
- As mensagens de erro devem ser claras e consistentes.
- O tempo médio de resposta deve ser inferior a 2 segundos.
- Apenas usuários autenticados devem acessar recursos protegidos.

---

## Suite de Testes

### Suite 01 - Autenticação

- CT001 - Login com credenciais válidas
- CT002 - Login com senha incorreta
- CT003 - Login sem informar senha

### Suite 02 - Cadastro de Usuários

- CT004 - Cadastro com dados válidos
- CT005 - Cadastro sem e-mail

### Suite 03 - Consulta de Usuários

- CT006 - Consulta autenticada
- CT007 - Consulta sem autenticação
- CT008 - Consulta de usuário existente
- CT009 - Consulta de usuário inexistente

### Suite 04 - Atualização de Usuários

- CT010 - Atualização com dados válidos
- CT011 - Atualização de usuário inexistente

### Suite 05 - Exclusão de Usuários

- CT012 - Exclusão de usuário existente
- CT013 - Exclusão de usuário inexistente

---

## Ferramentas Utilizadas

- Postman
- Swagger/OpenAPI
- GitHub
- Ambiente de Homologação da API

---

## Resultado Esperado

Ao final da execução dos testes, a API deverá apresentar comportamento consistente, seguro e confiável, atendendo aos requisitos funcionais e às regras de negócio estabelecidas para o sistema NeyFinance.