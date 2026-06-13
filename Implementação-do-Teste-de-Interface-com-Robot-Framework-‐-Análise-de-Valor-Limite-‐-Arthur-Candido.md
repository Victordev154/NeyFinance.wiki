*** Settings ***
Library    SeleniumLibrary

*** Variables ***
${URL}    https://seu-sistema.com/register

*** Test Cases ***
Senha Com 7 Caracteres
    Open Browser    ${URL}    chrome
    Input Text    id=name    João Silva
    Input Text    id=email   joao@email.com
    Input Text    id=password    1234567
    Click Button    id=register
    Page Should Contain    Senha deve possuir no mínimo 8 caracteres
    Close Browser

Senha Com 8 Caracteres
    Open Browser    ${URL}    chrome
    Input Text    id=name    João Silva
    Input Text    id=email   joao@email.com
    Input Text    id=password    12345678
    Click Button    id=register
    Page Should Contain    Cadastro realizado com sucesso
    Close Browser

Senha Com 9 Caracteres
    Open Browser    ${URL}    chrome
    Input Text    id=name    João Silva
    Input Text    id=email   joao@email.com
    Input Text    id=password    123456789
    Click Button    id=register
    Page Should Contain    Cadastro realizado com sucesso
    Close Browser