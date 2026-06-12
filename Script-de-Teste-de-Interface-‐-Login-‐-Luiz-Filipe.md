# Script de Teste de Interface — Login

## Ferramenta
Robot Framework + SeleniumLibrary

## Arquivo
O script de teste está disponível no repositório:

[tests/login_test.robot](https://github.com/Victordev154/NeyFinance/blob/main/tests/login_test.robot)

## Pré-requisitos para execução

1. Python instalado
2. Robot Framework instalado:
pip install robotframework
4. ChromeDriver instalado e no PATH
5. Back-end Spring Boot rodando em `http://localhost:8080`
6. Front-end rodando via Live Server em `http://127.0.0.1:5500`

## Comando de execução
robot tests/login_test.robot
## Casos de Teste Implementados

| ID | Descrição |
|---|---|
| CT01 | Login com credenciais válidas |
| CT02 | E-mail vazio |
| CT03 | Senha vazia |
| CT04 | Credenciais inválidas |
