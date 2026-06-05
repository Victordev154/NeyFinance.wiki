# Modelagem de Teste de API - NeyFinance

Para a modelagem dos testes da API do NeyFinance, aplicamos a técnica de **Análise de Valor Limite (AVL)** e **Particionamento por Equivalência** baseada nos Requisitos Funcionais e Regras de Negócio.

### Técnica Aplicada: Particionamento por Equivalência e Valor Limite
Dividimos as entradas em classes válidas (sucesso) e inválidas (erro) para garantir a integridade do sistema de transações.

#### Matriz de Modelagem de Casos de Teste (API)

| ID do Caso de Teste | Endpoint | Método | Entrada (Payload) | Resultado Esperado | Validação (Regra) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **CT-01** | `/api/transacoes` | POST | Valor positivo (>0), Data preenchida, Sem Categoria | Status 201 Created (Ganho Salvo) | RF 1, RdN 1, RdN 2 |
| **CT-02** | `/api/transacoes` | POST | Valor igual a 0, Data preenchida | Status 400 Bad Request | RdN 1 (Valor Zero) |
| **CT-03** | `/api/transacoes` | POST | Valor negativo (<0), Data preenchida | Status 400 Bad Request | RdN 1 (Valor Negativo) |
| **CT-04** | `/api/transacoes` | POST | Valor positivo, Data nula (`null`) | Status 400 Bad Request | RdN 2 (Data Obrigatória) |
| **CT-05** | `/api/transacoes` | POST | Despesa com Categoria válida | Status 201 Created (Gasto Salvo) | RF 2, RdN 3 |
| **CT-06** | `/api/transacoes` | POST | Despesa com Categoria nula (`null`) | Status 400 Bad Request | RF 2, RdN 3 (Categoria Obrigatória)|

---

## Técnica Aplicada: Tabela de Decisão (TD)
A Tabela de Decisão mapeia combinações de condições lógicas para validar regras de negócio complexas do sistema, como o fluxo de autenticação e segurança.

* **Contexto:** Fluxo de Login / Autenticação no NeyFinance.
* **Condições:** O e-mail existe? A senha coincide com o e-mail cadastrado?

### Matriz da Tabela de Decisão

| Condições / Regras | Regra 1 | Regra 2 | Regra 3 |
| :--- | :---: | :---: | :---: |
| O e-mail inserido existe no sistema? | **Não** | **Sim** | **Sim** |
| A senha digitada corresponde ao e-mail? | Irrelevante | **Não** | **Sim** |
| **Ações do Sistema** | | | |
| Bloquear acesso e retornar erro 401 (Unauthorized) | **X** | **X** | |
| Permitir acesso e gerar Token JWT de sessão | | | **X** |