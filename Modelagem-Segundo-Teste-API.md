# Modelagem do Segundo Teste de API - NeyFinance

Para este segundo ciclo de testes de API, focamos na validação do fluxo de gerenciamento de usuários e segurança de dados, aplicando a técnica de **Particionamento por Equivalência** na regra de e-mail único.

### Técnica Aplicada: Particionamento por Equivalência
Definição de classes válidas e inválidas para o preenchimento do campo de e-mail no cadastro do sistema.

#### Matriz de Casos de Teste (API - Usuários)

| ID do Caso de Teste | Endpoint | Método | Entrada (Payload) | Resultado Esperado | Validação (Regra) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **CT-API-07** | `/api/usuarios` | POST | Nome, senha e e-mail inédito | Status 201 Created (Usuário criado) | RdN 4 (E-mail Único) |
| **CT-API-08** | `/api/usuarios` | POST | Nome, senha e e-mail já existente | Status 409 Conflict (Erro de duplicidade) | RdN 4 (E-mail Único) |