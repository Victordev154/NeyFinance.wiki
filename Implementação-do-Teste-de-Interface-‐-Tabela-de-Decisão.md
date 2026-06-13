*** Settings ***
Library    SeleniumLibrary

*** Variables ***
${URL}    https://seu-sistema.com/login

*** Test Cases ***
CT01 - Login Válido
    Open Browser    ${URL}    chrome
    Input Text    id=email    usuario@email.com
    Input Text    id=password    Senha123
    Click Button    id=login
    Page Should Contain    Dashboard
    Close Browser

CT02 - Senha Incorreta
    Open Browser    ${URL}    chrome
    Input Text    id=email    usuario@email.com
    Input Text    id=password    senhaerrada
    Click Button    id=login
    Page Should Contain    Credenciais inválidas
    Close Browser

CT03 - Senha Não Informada
    Open Browser    ${URL}    chrome
    Input Text    id=email    usuario@email.com
    Click Button    id=login
    Page Should Contain    Campo obrigatório
    Close Browser

CT04 - E-mail Não Informado
    Open Browser    ${URL}    chrome
    Input Text    id=password    Senha123
    Click Button    id=login
    Page Should Contain    Campo obrigatório
    Close Browser