# Relatório de Execução — Teste de API (Cadastro)

## Ambiente de Testes

| Item | Valor |
|---|---|
| Ferramenta | Postman |
| Endpoint | POST /api/cadastro |
| Ambiente | Localhost |
| URL Base | http://localhost:3000 |
| Data de execução | 12/06/2026 |

## Evidências dos Casos de Teste

| Caso de Teste | Status Code Esperado | Status Code Obtido | Resultado Esperado | Resultado Obtido | Status |
|---|---|---|---|---|---|
| CT01 — Cadastro válido | 201 | 201 | Cadastro realizado com sucesso | Cadastro realizado com sucesso | Aprovado |
| CT02 — Nome obrigatório | 400 | 400 | Nome obrigatório | Nome obrigatório | Aprovado |
| CT03 — Email inválido | 400 | 400 | Email inválido | Email inválido | Aprovado |
| CT04 — Senha inválida | 400 | 400 | Senha inválida | Senha inválida | Aprovado |
| CT05 — Senhas diferentes | 400 | 400 | Senhas diferentes | Senhas diferentes | Aprovado |

## Arquivos de Evidência da Execução

| Arquivo | Descrição | Link |
|---|---|---|
| cadastro_run_results.json | Resultado da execução via Collection Runner | Abrir cadastro_run_results.json |
| cadastro_collection.json | Coleção Postman utilizada | Abrir cadastro_collection.json |

*Observação: Os links acima são exemplo. Coloque os arquivos exportados do Postman no repositório e atualize os links.*

## Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|---|---|---|
| 5 | 5 | 0 |

## Conclusão

Os testes automatizados executados via Postman para o endpoint `/api/cadastro` apresentaram conformidade com o comportamento esperado, sem divergências entre os resultados esperados e os resultados obtidos.