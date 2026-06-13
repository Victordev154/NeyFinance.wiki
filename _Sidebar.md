# Relatório de Execução — Teste de Interface (Login)

## Ambiente de Testes

| Item | Valor |
|---|---|
| Ferramenta | Robot Framework |
| Biblioteca | SeleniumLibrary |
| Navegador | Google Chrome |
| Ambiente | Localhost |
| URL | http://localhost:3000/login |
| Data de execução | 12/06/2026 |

## Evidências dos Casos de Teste

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
|---|---|---|---|
| CT06 — Login válido | Login realizado com sucesso | Login realizado com sucesso | Aprovado |
| CT07 — Usuário não encontrado | Usuário não encontrado | Usuário não encontrado | Aprovado |
| CT08 — Senha inválida | Senha inválida | Senha inválida | Aprovado |
| CT09 — Campos vazios | Usuário ou senha inválidos | Usuário ou senha inválidos | Aprovado |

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
| 4 | 4 | 0 |

## Conclusão

Os testes automatizados executados utilizando Robot Framework e SeleniumLibrary apresentaram conformidade com o comportamento esperado da tela de login, sem divergências entre os resultados esperados e os resultados obtidos.