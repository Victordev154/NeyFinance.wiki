# Implementação — Robot Framework com SeleniumLibrary

## Arquivo: `login.robot`

```robot
*** Settings ***
Library    SeleniumLibrary

Suite Setup       Dado que o usuário acessa a tela de login
Suite Teardown    E fecha o navegador

*** Variables ***
${URL}                 http://localhost:3000/login
${BROWSER}             chrome

${INPUT_EMAIL}         id=email
${INPUT_SENHA}         id=senha
${BOTAO_ENTRAR}        id=btnEntrar
${MENSAGEM}            id=mensagem

*** Test Cases ***
CT06 - Deve realizar login com dados válidos
    Dado que o usuário informa o email    joao@email.com
    E informa a senha    12345678
    Quando solicitar o login
    Então o sistema deve apresentar a mensagem    Login realizado com sucesso

CT07 - Deve validar usuário não encontrado
    Dado que o usuário informa o email    naoexiste@email.com
    E informa a senha    12345678
    Quando solicitar o login
    Então o sistema deve apresentar a mensagem    Usuário não encontrado

CT08 - Deve validar senha inválida
    Dado que o usuário informa o email    joao@email.com
    E informa a senha    senhaerrada
    Quando solicitar o login
    Então o sistema deve apresentar a mensagem    Senha inválida

CT09 - Deve validar campos vazios
    Dado que o usuário informa o email
    E informa a senha
    Quando solicitar o login
    Então o sistema deve apresentar a mensagem    Usuário ou senha inválidos

*** Keywords ***
Dado que o usuário acessa a tela de login
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window

Dado que o usuário informa o email
    [Arguments]    ${email}=${EMPTY}
    Input Text    ${INPUT_EMAIL}    ${email}

E informa a senha
    [Arguments]    ${senha}=${EMPTY}
    Input Password    ${INPUT_SENHA}    ${senha}

Quando solicitar o login
    Click Button    ${BOTAO_ENTRAR}

Então o sistema deve apresentar a mensagem
    [Arguments]    ${mensagem}
    Element Text Should Be    ${MENSAGEM}    ${mensagem}

E fecha o navegador
    Close Browser
```

## Execução dos Testes

```
robot login.robot
```