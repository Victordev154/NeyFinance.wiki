# Plano de Qualidade (PQ)

## 1. Atributos de Qualidade Relevantes (ISO/IEC 25010)

### 1.1 Adequação Funcional

**Justificativa:**
O NeyFinance é um sistema de controle financeiro. Portanto, os cálculos de receitas, despesas, saldo e lucro devem refletir corretamente os valores informados pelo usuário.

**Meta de Qualidade:**
- 100% dos cálculos de saldo e lucro devem apresentar resultados corretos durante os testes.

**Métrica:**
- Taxa de Erro de Cálculo = (Quantidade de cálculos incorretos / Quantidade total de cálculos testados) × 100
- Meta: 0% de erro.

**Metodologia de Validação:**
- Executar testes manuais cadastrando receitas e despesas conhecidas.
- Conferir os resultados utilizando calculadora externa.
- Comparar o saldo exibido pelo sistema com o valor esperado.
- Registrar evidências dos testes realizados.

---

### 1.2 Segurança

**Justificativa:**
O sistema armazena informações financeiras pessoais dos usuários, exigindo proteção contra acessos indevidos.

**Meta de Qualidade:**
- Nenhum usuário não autenticado deve conseguir acessar informações financeiras protegidas.

**Métrica:**
- Taxa de Acesso Indevido = (Número de acessos indevidos bem-sucedidos / Número total de tentativas de acesso) × 100
- Meta: 0% de acessos indevidos.

**Metodologia de Validação:**
- Tentar acessar páginas protegidas sem realizar login.
- Tentar acessar URLs internas diretamente pelo navegador.
- Verificar se o sistema redireciona o usuário para a tela de autenticação.
- Registrar os resultados de cada tentativa.

---

### 1.3 Usabilidade

**Justificativa:**
O público-alvo é composto principalmente por freelancers e profissionais autônomos que precisam registrar informações rapidamente.

**Meta de Qualidade:**
- Um novo usuário deve conseguir cadastrar uma despesa em até 30 segundos durante a primeira utilização.

**Métrica:**
- Tempo Médio de Cadastro = Soma dos tempos de execução / Quantidade de usuários avaliados
- Meta: até 30 segundos.

**Metodologia de Validação:**
- Selecionar usuários sem experiência prévia com o sistema.
- Solicitar o cadastro de uma despesa simples.
- Cronometrar o tempo necessário para concluir a tarefa.
- Calcular o tempo médio obtido.

---

## 2. Resumo das Métricas

| Atributo | Métrica | Meta |
|-----------|-----------|-----------|
| Adequação Funcional | Taxa de Erro de Cálculo | 0% |
| Segurança | Taxa de Acesso Indevido | 0% |
| Usabilidade | Tempo Médio de Cadastro | ≤ 30 segundos |

---

## 3. Procedimentos de Avaliação

### Adequação Funcional
- Cadastro de receitas.
- Cadastro de despesas.
- Conferência manual dos cálculos.
- Comparação entre resultado esperado e resultado exibido.

### Segurança
- Acesso sem autenticação.
- Tentativas de acesso direto por URL.
- Verificação do bloqueio e redirecionamento.

### Usabilidade
- Execução de tarefas por novos usuários.
- Cronometragem do processo.
- Registro do tempo necessário para conclusão.

---

## 4. Considerações Futuras

Caso o sistema evolua para um ambiente de produção com grande número de usuários, poderão ser realizados:

### Testes de Desempenho
- Simulação de múltiplos acessos simultâneos para avaliar estabilidade e tempo de resposta.

### Testes de Segurança Avançados
- Análises de vulnerabilidade.
- Testes de intrusão (Pentest).
- Avaliação de proteção dos dados financeiros armazenados.
