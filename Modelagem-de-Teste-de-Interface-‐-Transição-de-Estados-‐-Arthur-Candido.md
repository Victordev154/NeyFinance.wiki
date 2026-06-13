# Modelagem de Teste de Interface - Transição de Estados

## Técnica Utilizada

Transição de Estados

## Funcionalidade Testada

Tela de Login do NeyFinance

## Objetivo

Validar as possíveis mudanças de estado da tela de login conforme as ações realizadas pelo usuário.

## Estados Identificados

| Estado | Descrição |
|----------|------------|
| E1 | Tela de login carregada |
| E2 | Dados preenchidos |
| E3 | Login realizado com sucesso |
| E4 | Mensagem de erro exibida |

## Eventos

| Evento | Descrição |
|----------|------------|
| EV1 | Usuário informa credenciais válidas |
| EV2 | Usuário informa credenciais inválidas |
| EV3 | Usuário clica no botão Entrar |
| EV4 | Usuário corrige os dados |

## Tabela de Transição

| Estado Atual | Evento | Próximo Estado |
|-------------|---------|----------------|
| E1 | EV1 | E2 |
| E1 | EV2 | E2 |
| E2 | EV3 com dados válidos | E3 |
| E2 | EV3 com dados inválidos | E4 |
| E4 | EV4 | E2 |

## Casos de Teste

### CT01 - Login com sucesso

**Estado Inicial:** E1

**Ações:**
1. Informar e-mail válido.
2. Informar senha válida.
3. Clicar em Entrar.

**Resultado Esperado:**
Sistema deve transicionar para E3 (Login realizado com sucesso).

---

### CT02 - Login com senha incorreta

**Estado Inicial:** E1

**Ações:**
1. Informar e-mail válido.
2. Informar senha incorreta.
3. Clicar em Entrar.

**Resultado Esperado:**
Sistema deve transicionar para E4 (Mensagem de erro exibida).

---

### CT03 - Correção após erro

**Estado Inicial:** E4

**Ações:**
1. Corrigir credenciais.
2. Clicar em Entrar.

**Resultado Esperado:**
Sistema retorna para E2 e posteriormente para E3.