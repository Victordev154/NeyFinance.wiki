*** Settings ***
Library    SeleniumLibrary

*** Variables ***
${URL}             http://localhost:5500/login.html
${BROWSER}         chrome

${EMAIL}           id=f-email
${SENHA}           id=f-senha
${BTN_LOGIN}       id=btn-login

${BTN_SAIR}        xpath=//button[contains(.,'Sair')]

${EMAIL_VALIDO}    teste@email.com
${SENHA_VALIDA}    123456

*** Test Cases ***

CT01 - Login valido
    Abrir Tela Login
    Fazer Login    ${EMAIL_VALIDO}    ${SENHA_VALIDA}
    Location Should Contain    dashboard
    Fazer Logout
    Fechar Navegador

CT02 - Senha incorreta
    Abrir Tela Login
    Fazer Login    ${EMAIL_VALIDO}    senhaerrada
    Location Should Contain    login
    Fechar Navegador

CT03 - Usuario inexistente
    Abrir Tela Login
    Fazer Login    inexistente@email.com    123456
    Location Should Contain    login
    Fechar Navegador

CT04 - Recuperacao apos erro
    Abrir Tela Login
    Fazer Login    ${EMAIL_VALIDO}    senhaerrada
    Location Should Contain    login

    Clear Element Text    ${EMAIL}
    Clear Element Text    ${SENHA}

    Fazer Login    ${EMAIL_VALIDO}    ${SENHA_VALIDA}
    Location Should Contain    dashboard

    Fazer Logout
    Fechar Navegador

*** Keywords ***

Abrir Tela Login
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window

Fazer Login
    [Arguments]    ${email}    ${senha}
    Input Text        ${EMAIL}    ${email}
    Input Password    ${SENHA}    ${senha}
    Click Button      ${BTN_LOGIN}
    Sleep    2s

Fazer Logout
    Wait Until Element Is Visible    ${BTN_SAIR}    5s
    Click Element    ${BTN_SAIR}
    Sleep    1s

Fechar Navegador
    Close Browser