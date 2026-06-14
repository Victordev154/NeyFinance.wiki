# Análise e Controle de Riscos (FMEA)

## Introdução

A Análise de Modos de Falha e Efeitos (FMEA) é uma técnica utilizada para identificar possíveis falhas em um produto e avaliar seus impactos sobre os serviços oferecidos ao usuário. No contexto do projeto NeyFinance, a FMEA foi aplicada ao software com o objetivo de antecipar problemas, avaliar seus riscos e definir estratégias de controle por meio de testes.

Para cada modo de falha são avaliados:

- **Severidade (S):** impacto da falha para o serviço oferecido ao usuário.
- **Ocorrência (O):** probabilidade da falha ocorrer.
- **Detecção (D):** dificuldade de detectar a falha antes que afete o usuário.

O Número de Prioridade de Risco (RPN) é calculado pela fórmula:

```text
RPN = S × O × D
```

Quanto maior o RPN, maior a prioridade de tratamento do risco.

---

# Tabela FMEA

| Função | Modo de Falha | Efeito no Serviço | Possível Causa | S | O | D | RPN | Controle de Risco (Teste Relacionado) |
|----------|----------|----------|----------|---|---|---|---|----------|
| Criar transação | A transação é enviada pelo usuário, mas não é persistida no banco de dados | O saldo financeiro apresentado ao usuário torna-se incorreto e incompleto | Falha na API ou erro de persistência | 9 | 5 | 4 | 180 | Teste de API de criação de transação (POST) validando persistência dos dados |
| Criar transação | O sistema aceita valores negativos ou inválidos para receitas | Demonstrativos financeiros incorretos, comprometendo a confiabilidade dos resultados | Ausência de validação dos dados de entrada | 8 | 6 | 5 | 240 | Teste de validação utilizando Análise de Valor Limite e Classes de Equivalência |
| Login | Usuário válido não consegue autenticar | Usuário fica impossibilitado de acessar os serviços financeiros do sistema | Falha de autenticação ou comunicação com backend | 9 | 4 | 3 | 108 | Teste de API e Interface para autenticação de usuário |
| Listagem de transações | Transações cadastradas não são exibidas na consulta | Usuário não consegue visualizar seu histórico financeiro | Erro de consulta ou recuperação de dados | 7 | 5 | 4 | 140 | Teste de API GET e teste de interface da tela de listagem |
| Exclusão de transação | O sistema exclui uma transação diferente da selecionada | Histórico financeiro fica inconsistente e dados corretos são perdidos | Erro na lógica de identificação do registro | 10 | 3 | 6 | 180 | Teste de exclusão validando identificação correta do item removido |

---

# Priorização dos Riscos

| Risco | RPN | Prioridade |
|---------|---------|---------|
| Aceitação de valores inválidos em transações | 240 | Alta |
| Falha ao salvar transações | 180 | Alta |
| Exclusão incorreta de transações | 180 | Alta |
| Falha na listagem de transações | 140 | Média |
| Falha de autenticação | 108 | Média |

---

# Matriz de Risco

A matriz de risco foi construída considerando Severidade (S) e Ocorrência (O).

### Classificação

- 🔴 Alto Risco: Severidade ≥ 8 e Ocorrência ≥ 5
- 🟡 Médio Risco: Severidade ≥ 6 e Ocorrência ≥ 4
- 🔵 Baixo Risco: Demais situações

> Inserir aqui a imagem da matriz FMEA gerada para o projeto.

---

# Estratégia de Controle

Os riscos identificados serão controlados por meio de testes específicos associados diretamente aos modos de falha:

| Modo de Falha | Tipo de Teste |
|----------|----------|
| Transação não persistida | Teste de API (POST) |
| Aceitação de valores inválidos | Teste de API com BVA e Classes de Equivalência |
| Falha de autenticação | Teste de API e Teste de Interface |
| Falha na listagem | Teste de API (GET) e Interface |
| Exclusão incorreta | Teste de API (DELETE) e Interface |

---

# Conclusão

A análise FMEA permitiu identificar os principais riscos associados ao NeyFinance e definir mecanismos de controle baseados em testes. Os riscos de maior prioridade estão relacionados à validação de valores financeiros, persistência de transações e exclusão de registros, pois afetam diretamente a confiabilidade das informações apresentadas ao usuário.