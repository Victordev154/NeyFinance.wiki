*** Settings ***
Library    SeleniumLibrary

*** Variables ***
${URL}                 http://localhost:5500/cadastro.html
${BROWSER}             chrome

${NOME}                id=nome
${EMAIL}               id=email
${SENHA}               id=senha
${CONFIRMAR}           id=confirmarSenha
${BTN_CADASTRAR}       id=btnCadastrar
${MENSAGEM}            id=mensagem

*** Test Cases ***

CT01 - Senha abaixo do limite
    Realizar Cadastro    Joao Silva    joao@email.com    1234567
    Verificar Mensagem   Senha invalida

CT02 - Senha no limite minimo
    Realizar Cadastro    Joao Silva    joao@email.com    12345678
    Verificar Mensagem   Cadastro realizado com sucesso

CT03 - Senha acima do limite minimo
    Realizar Cadastro    Joao Silva    joao@email.com    123456789
    Verificar Mensagem   Cadastro realizado com sucesso

CT04 - Senha proxima ao limite maximo
    Realizar Cadastro    Joao Silva    joao@email.com    1234567890123456789
    Verificar Mensagem   Cadastro realizado com sucesso

CT05 - Senha no limite maximo
    Realizar Cadastro    Joao Silva    joao@email.com    12345678901234567890
    Verificar Mensagem   Cadastro realizado com sucesso

CT06 - Senha acima do limite maximo
    Realizar Cadastro    Joao Silva    joao@email.com    123456789012345678901
    Verificar Mensagem   Senha invalida

*** Keywords ***

Realizar Cadastro
    [Arguments]    ${nome}    ${email}    ${senha}

    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window

    Input Text        ${NOME}       ${nome}
    Input Text        ${EMAIL}      ${email}
    Input Password    ${SENHA}      ${senha}
    Input Password    ${CONFIRMAR}  ${senha}

    Click Button      ${BTN_CADASTRAR}

Verificar Mensagem
    [Arguments]    ${mensagem}

    Element Should Contain    ${MENSAGEM}    ${mensagem}

    Close Browser