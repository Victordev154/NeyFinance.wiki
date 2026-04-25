## Introdução

A Análise de Modos de Falha e Efeitos (FMEA) é uma técnica utilizada para identificar possíveis falhas em um produto e avaliar seus impactos no funcionamento do sistema. No contexto deste projeto, a FMEA foi aplicada com foco no software NeyFinance, considerando apenas aspectos relacionados ao produto, desconsiderando fatores de processo, gestão ou operação.

O objetivo é antecipar possíveis problemas, analisar sua criticidade por meio dos critérios de Severidade (S), Ocorrência (O) e Detecção (D), e definir ações de controle baseadas em testes. A partir desses critérios, é calculado o Número de Prioridade de Risco (RPN), que auxilia na priorização das falhas mais críticas.

## Tabela FMEA

| Função | Modo de Falha | Efeito | Causa | S | O | D | RPN | Ação |
|--------|--------------|--------|-------|---|---|---|-----|------|
| Criar transação | Não salva | Perda de dados | Erro na API | 9 | 5 | 4 | 180 | Teste de API |
| Criar transação | Valor incorreto | Dados errados | Falta de validação | 8 | 6 | 5 | 240 | Teste de validação |
| Login | Não autentica | Usuário não acessa | Erro backend | 9 | 4 | 3 | 108 | Teste de autenticação |
| Listagem | Não carrega dados | Usuário não vê info | Falha banco | 7 | 5 | 4 | 140 | Teste de consulta |
| Exclusão | Deleta errado | Perda indevida | Bug lógica | 10 | 3 | 6 | 180 | Teste de exclusão |

## Cálculo do RPN

O Número de Prioridade de Risco (RPN) é calculado a partir da multiplicação dos seguintes fatores:

- Severidade (S): impacto da falha no sistema
- Ocorrência (O): frequência com que a falha pode ocorrer
- Detecção (D): dificuldade de identificar a falha

Fórmula:

RPN = S × O × D

Quanto maior o valor do RPN, maior a prioridade de atenção para a falha identificada.

## Matriz FMEA

A matriz de risco foi construída com base na Severidade (S) e Ocorrência (O) dos modos de falha identificados.

- 🔴 Alto risco: S ≥ 8 e O ≥ 6  
- 🟡 Médio risco: S ≥ 6 e O ≥ 4  
- 🔵 Baixo risco: demais casos  

<img width="900" height="700" alt="matriz_fmea_final" src="https://github.com/user-attachments/assets/753857a9-1236-46f0-854b-909411f968d1" />
