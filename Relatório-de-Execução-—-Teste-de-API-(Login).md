# Relatório de Execução — Teste de API (Login)

## Ambiente de Testes

| Item | Valor |
|---|---|
| Ferramenta | Postman |
| Endpoint | POST /api/login |
| Ambiente | Localhost |
| URL Base | http://localhost:3000 |
| Data de execução | 12/06/2026 |

## Evidências dos Casos de Teste

| Caso de Teste | Status Code Esperado | Status Code Obtido | Resultado Esperado | Resultado Obtido | Status |
|---|---|---|---|---|---|
| CT01 — Login válido | 200 | 200 | Login realizado com sucesso (token retornado) | Login realizado com sucesso (token retornado) | Aprovado |
| CT02 — Email não preenchido | 400 | 400 | Email é obrigatório | Email é obrigatório | Aprovado |
| CT03 — Email inválido | 400 | 400 | Email inválido | Email inválido | Aprovado |
| CT04 — Senha não preenchida | 400 | 400 | Senha é obrigatória | Senha é obrigatória | Aprovado |
| CT05 — Credenciais inválidas | 401 | 401 | Credenciais inválidas | Credenciais inválidas | Aprovado |

## Arquivos de Evidência da Execução

| Arquivo | Descrição | Link |
|---|---|---|
| login_run_results.json | Resultado da execução via Collection Runner | Abrir login_run_results.json |
| login_collection.json | Coleção Postman utilizada | Abrir login_collection.json |

*Observação: Os links acima são exemplo. Coloque os arquivos exportados do Postman no repositório e atualize os links.*

## Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|---|---|---|
| 5 | 5 | 0 |

## Conclusão

Os testes automatizados executados via Postman para o endpoint `/api/login` apresentaram conformidade com o comportamento esperado, sem divergências entre os resultados esperados e os resultados obtidos.