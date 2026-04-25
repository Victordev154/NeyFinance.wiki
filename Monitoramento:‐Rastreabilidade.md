R1 – Cadastro de usuário
R2 – Login
R3 – Criar transação
R4 – Listar transações
R5 – Excluir transação

F1 – Não salva transação
F2 – Valor incorreto
F3 – Falha no login
F4 – Não carrega dados
F5 – Exclusão incorreta

## Matriz de Rastreabilidade

| Teste | R1 | R2 | R3 | R4 | R5 | F1 | F2 | F3 | F4 | F5 |
|------|----|----|----|----|----|----|----|----|----|----|
| T1   | A  | -  | -  | -  | -  | -  | -  | -  | -  | -  |
| T2   | -  | A  | -  | -  | -  | -  | -  | -  | -  | -  |
| T3   | -  | -  | C  | -  | -  | -  | -  | -  | -  | -  |
| T4   | -  | -  | -  | I  | -  | -  | -  | -  | -  | -  |
| T5   | -  | -  | -  | -  | P  | -  | -  | -  | -  | -  |
| TF1  | -  | -  | -  | -  | -  | A  | -  | -  | -  | -  |
| TF2  | -  | -  | -  | -  | -  | -  | C  | -  | -  | -  |
| TF3  | -  | -  | -  | -  | -  | -  | -  | I  | -  | -  |
| TF4  | -  | -  | -  | -  | -  | -  | -  | -  | P  | -  |
| TF5  | -  | -  | -  | -  | -  | -  | -  | -  | -  | R  |

## Estados dos Testes

- P: Pendente
- C: Em construção
- I: Implementado
- A: Aprovado
- R: Reprovado
- -: Não se aplica

## Descrição

A matriz de rastreabilidade permite acompanhar a relação entre requisitos, modos de falha e testes, garantindo que todos os elementos do sistema sejam devidamente validados.

Os testes de aceite estão relacionados aos requisitos do sistema, enquanto os testes de controle de falha estão associados aos modos de falha identificados na FMEA.

## Monitoramento

A matriz de rastreabilidade permite o acompanhamento contínuo do estado dos testes, possibilitando identificar rapidamente quais requisitos e modos de falha ainda não foram totalmente validados.