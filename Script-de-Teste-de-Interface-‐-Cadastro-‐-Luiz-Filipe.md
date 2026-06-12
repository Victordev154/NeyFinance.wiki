# Script de Teste de Interface — Cadastro

## Ferramenta
Robot Framework + SeleniumLibrary

## Arquivo
O script de teste está disponível no repositório:

[tests/cadastro_test.robot](https://github.com/Victordev154/NeyFinance/blob/main/tests/cadastro_test.robot)

## Pré-requisitos para execução

1. Python instalado
2. Robot Framework instalado:
pip install robotframework
3. SeleniumLibrary instalada:
pip install robotframework-seleniumlibrary
4. ChromeDriver instalado e no PATH
5. Back-end Spring Boot rodando em `http://localhost:8080`
6. Front-end rodando via Live Server em `http://127.0.0.1:5500`

## Comando de execução
robot tests/cadastro_test.robot
## Casos de Teste Implementados

| ID | Descrição |
|---|---|
| CT01 | Cadastro com dados válidos |
| CT02 | E-mail sem @ |
| CT03 | E-mail vazio |
| CT04 | Senha curta (menos de 8 caracteres) |
| CT05 | Senha vazia |
