**1. Atributos de Qualidade Relevantes (ISO 25010)**

Adequação Funcional :

Justificativa: Como é um app financeiro, o sistema precisa realizar os cálculos de saldo e lucro sem erros.
Meta: 100% das funções de cálculo devem apresentar resultados corretos em testes manuais.

Segurança :

Justificativa: O usuário confiará dados de renda e gastos ao app. A privacidade é fundamental.
Meta: O sistema deve impedir o acesso de qualquer usuário não autenticado aos dados de terceiros em 100% das tentativas.

Usabilidade :

Justificativa : O freelancer precisa de agilidade. Se o app for difícil de usar, ele será abandonado.
Meta : Um novo usuário deve conseguir realizar o cadastro de uma despesa em menos de 30 segundos na primeira tentativa.

**2. Metodologia para Validação** -> Aqui descrevemos como vamos medir se as metas acima foram atingidas:

Métricas Utilizadas:

Taxa de Erro de Cálculo: (Total de cálculos errados / Total de testes realizados).
Tempo de Execução da Tarefa: Cronometragem do tempo para completar um cadastro.
Exatidão do Saldo: Conferência se a soma de (Entradas - Saídas) resulta no valor correto exibido na tela.

Ferramentas e Procedimentos:

Teste de Mesa (Manual): Utilizaremos uma calculadora externa para conferir se os valores que o usuário digitou batem com o "Total Disponível" que o software mostra em texto.
Roteiro de Cliques: Seguiremos um passo a passo para garantir que o botão "Salvar" realmente guarde a informação e que o botão "Excluir" remova o item da lista corretamente.
Validação de Campos: Testar se o sistema avisa o usuário caso ele esqueça de preencher o valor ou a categoria (conforme a nossa RdN 03).

**3. Métodos em Cenário Real**

Testes de Carga : Em um cenário real, usaríamos uma ferramentas para simular 10.000 freelancers acessando o ZenFinance ao mesmo tempo para garantir que o servidor não caia.

Testes de Intrusão : Contratação de especialistas em segurança para tentar "hackear" o sistema e encontrar brechas nos dados financeiros.
