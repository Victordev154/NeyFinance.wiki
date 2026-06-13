# Relatório de Execução — Teste de Interface (Cadastro)

## Ambiente de Testes

| Item | Valor |
|---|---|
| Ferramenta | Robot Framework |
| Biblioteca | SeleniumLibrary |
| Navegador | Google Chrome |
| Ambiente | Localhost |
| URL | http://localhost:3000/cadastro |
| Data de execução | 12/06/2026 |

## Evidências dos Casos de Teste

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
|---|---|---|---|
| CT01 — Cadastro válido | Cadastro realizado com sucesso | Cadastro realizado com sucesso | Aprovado |
| CT02 — Nome obrigatório | Nome obrigatório | Nome obrigatório | Aprovado |
| CT03 — Email inválido | Email inválido | Email inválido | Aprovado |
| CT04 — Senha inválida | Senha inválida | Senha inválida | Aprovado |
| CT05 — Senhas diferentes | Senhas diferentes | Senhas diferentes | Aprovado |

## Arquivos de Evidência da Execução

| Arquivo | Descrição | Link |
|---|---|---|
| report.html | Resumo executivo da execução dos testes | Abrir report.html |
| log.html | Log detalhado da execução dos testes | Abrir log.html |
| output.xml | Resultado bruto da execução dos testes | Abrir output.xml |

*Observação: Coloque os arquivos report.html, log.html e output.xml gerados pelo Robot Framework no repositório e atualize os links acima.*

## Comando de execução utilizado
## Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|---|---|---|
| 5 | 5 | 0 |

## Conclusão

Os testes automatizados executados utilizando Robot Framework e SeleniumLibrary apresentaram conformidade com o comportamento esperado da tela de cadastro, sem divergências entre os resultados esperados e os resultados obtidos.