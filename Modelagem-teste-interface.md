# Modelagem do Testes de Interface de Usuário (UI) - NeyFinance

Este plano de testes modela as validações visuais na tela inicial do sistema NeyFinance, focando na atualização automática do painel de controle de lucros e na correta exibição dos dados para o usuário (UX).

### Técnica Aplicada: Teste Baseado em Transição de Estados / Critérios de Aceitação
Mapeamento do comportamento visual e da atualização dos componentes da interface gráfica após as interações de inserção de dados.

#### Matriz de Casos de Teste de Interface (Front-End)

| ID do Caso de Teste | Componente de UI | Ação do Usuário | Comportamento Esperado da Tela | Validação (Regra) |
| :--- | :--- | :--- | :--- | :--- |
| **CT-UI-01** | Painel de Resumo de Lucro | Adicionar um Ganho válido de R$ 1.000,00 | O saldo exibido no painel deve somar R$ 1.000,00 instantaneamente em tela. | RF 03 (Atualização instantânea) |
| **CT-UI-02** | Painel de Resumo de Lucro | Adicionar um Gasto válido de R$ 300,00 | O saldo exibido no painel deve subtrair R$ 300,00 instantaneamente em tela. | RF 03 (Cálculo automático) |