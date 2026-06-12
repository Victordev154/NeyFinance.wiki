# Modelagem de Teste de Interface – Transição de Estados

## Funcionalidade
Login de Usuário

## Técnica Utilizada
Transição de Estados

## Estados do Sistema

E1 – Usuário deslogado

E2 – Credenciais informadas

E3 – Login realizado

E4 – Erro de autenticação

## Diagrama de Transição

E1 → Informar credenciais válidas → E2

E2 → Clicar em Entrar → E3

E1 → Informar credenciais inválidas → E2

E2 → Clicar em Entrar → E4

## Casos de Teste

| Caso | Estado Inicial | Ação | Estado Esperado |
|--------|--------|--------|--------|
| CT01 | Deslogado | Login válido | Login realizado |
| CT02 | Deslogado | Senha incorreta | Erro de autenticação |
| CT03 | Deslogado | Email inexistente | Erro de autenticação |
| CT04 | Erro de autenticação | Corrigir credenciais | Login realizado |

### CT01 – Login válido

Email: usuario@teste.com

Senha: 123456

Resultado esperado:
Usuário autenticado e redirecionado para a página principal.

### CT02 – Senha incorreta

Email: usuario@teste.com

Senha: 000000

Resultado esperado:
Mensagem de erro de autenticação.

### CT03 – Email inexistente

Email: inexistente@teste.com

Senha: 123456

Resultado esperado:
Mensagem de erro de autenticação.

### CT04 – Correção após erro

Após falha de login, informar credenciais válidas.

Resultado esperado:
Login realizado com sucesso.