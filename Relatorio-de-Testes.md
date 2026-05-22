# Relatório de Execução de Testes de API - Ciclo 01

**Data da Execução:** 21/05/2026  
**Ferramenta Utilizada:** Postman  
**Ambiente:** API Local / Teste  
**Status Geral do Ciclo:** 🟢 100% Sucesso (Pass)

Este relatório apresenta os resultados consolidados obtidos após a execução da suíte de testes automatizados na API do sistema **NeyFinance**, cobrindo os Requisitos Funcionais e as Regras de Negócio descritas na documentação.

### 📊 Sumário dos Resultados

* **Total de Casos de Teste Planejados:** 6
* **Testes Executados:** 6
* **Testes com Sucesso (PASSED):** 6
* **Testes com Falha (FAILED):** 0

---

### 🔍 Detalhamento por Cenário de Teste

#### **CT-01: Cadastro de Ganho Válido**
* **Objetivo:** Validar se o sistema permite salvar um ganho com valor positivo e data preenchida.
* **Resultado:** **PASSED** ✅
* **Evidência:** A API retornou HTTP Status `201 Created` e a mensagem de confirmação esperada. (Cobre: RF 1, RdN 1 e RdN 2).

#### **CT-02: Bloqueio de Transação com Valor Zero**
* **Objetivo:** Garantir que o sistema impeça o cadastro de transações sem valor.
* **Resultado:** **PASSED** ✅
* **Evidência:** Retornou HTTP Status `400 Bad Request` e barrou o registro conforme a RdN 1.

#### **CT-03: Bloqueio de Transação com Valor Negativo**
* **Objetivo:** Impedir que valores negativos corrompam o cálculo do saldo.
* **Resultado:** **PASSED** ✅
* **Evidência:** Retornou HTTP Status `400 Bad Request` emitindo o alerta de erro correto (RdN 1).

#### **CT-04: Bloqueio de Transação Sem Data**
* **Objetivo:** Validar a obrigatoriedade do preenchimento da data do lançamento.
* **Resultado:** **PASSED** ✅
* **Evidência:** Retornou HTTP Status `400 Bad Request` exigindo o preenchimento de dia e mês (RdN 2).

#### **CT-05: Cadastro de Gasto/Despesa com Categoria**
* **Objetivo:** Validar se uma despesa é salva com sucesso quando associada a uma categoria válida.
* **Resultado:** **PASSED** ✅
* **Evidência:** Retornou HTTP Status `201 Created` e salvou o registro corretamente (RF 2).

#### **CT-06: Bloqueio de Gasto/Despesa Sem Categoria**
* **Objetivo:** Garantir o impedimento do salvamento de despesas sem classificação.
* **Resultado:** **PASSED** ✅
* **Evidência:** Retornou HTTP Status `400 Bad Request` e exibiu o alerta impedindo o salvamento sem categoria (RdN 3).

---

### 🏁 Conclusão
A suíte de testes provou que o backend do **NeyFinance** está robusto e aplicando corretamente todos os mecanismos de defesa e validação de dados especificados. Nenhuma inconsistência foi encontrada durante este ciclo de execução.