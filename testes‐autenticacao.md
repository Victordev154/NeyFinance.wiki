## T1 – Cadastro de usuário

### Identificação
- ID do Teste: T1
- Tipo de Teste: Aceite
- Técnica: Partição de Equivalência

### Descrição
- Validar cadastro com dados válidos e inválidos

### Dados de Entrada
- Válido: email correto, senha forte
- Inválido: email vazio, senha curta

### Resultado Esperado
- Válido: cadastro realizado
- Inválido: erro exibido

## T2 – Valor de transação

### Identificação
- ID do Teste: T2
- Tipo de Teste: Aceite
- Técnica: Valor de Borda

### Descrição
- Testar limites do valor da transação

### Dados de Entrada
- 0 (mínimo)
- 1 (válido mínimo)
- valor máximo permitido
- valor acima do limite

### Resultado Esperado
- Valores dentro do limite aceitos
- Fora do limite rejeitados

## TF1 – Autenticação

### Identificação
- ID do Teste: TF1
- Tipo de Teste: Falha
- Técnica: Tabela de Decisão

### Descrição
- Validar comportamento do login

### Condições
| Usuário válido | Senha válida | Resultado |
|---------------|-------------|----------|
| Sim           | Sim         | Acesso permitido |
| Sim           | Não         | Acesso negado |
| Não           | Sim         | Acesso negado |
| Não           | Não         | Acesso negado |