# Modelagem de Teste de Interface – Transição de Estados

## Objetivo

Validar as mudanças de estado da tela de login conforme as ações realizadas pelo usuário.

---

# Técnica Utilizada

## Transição de Estados

A técnica verifica se o sistema realiza corretamente a mudança entre estados válidos e inválidos durante a navegação do usuário.

---

# Funcionalidade Testada

Tela de Login

---

# Diagrama de Estados

```text
[Deslogado]
      |
      | Login válido
      V
[Logado]
      |
      | Logout
      V
[Deslogado]

[Deslogado]
      |
      | Login inválido
      V
[Erro de Autenticação]
      |
      | Corrigir credenciais
      V
[Deslogado]
```

---

# Estados

| Estado | Descrição |
|----------|----------|
| Deslogado | Usuário ainda não autenticado |
| Logado | Usuário autenticado com sucesso |
| Erro de Autenticação | Credenciais inválidas |

---

# Casos de Teste

## CT01 – Login válido

**Estado Inicial**

```text
Deslogado
```

**Ação**

```text
Informar usuário e senha válidos
```

**Resultado Esperado**

```text
Estado Logado
Dashboard exibido
```

---

## CT02 – Login inválido

**Estado Inicial**

```text
Deslogado
```

**Ação**

```text
Informar senha incorreta
```

**Resultado Esperado**

```text
Estado Erro de Autenticação
Mensagem de erro exibida
```

---

## CT03 – Usuário inexistente

**Estado Inicial**

```text
Deslogado
```

**Ação**

```text
Informar usuário inexistente
```

**Resultado Esperado**

```text
Estado Erro de Autenticação
```

---

## CT04 – Recuperação após erro

**Estado Inicial**

```text
Erro de Autenticação
```

**Ação**

```text
Corrigir usuário e senha
```

**Resultado Esperado**

```text
Estado Logado
```

---

## CT05 – Logout

**Estado Inicial**

```text
Logado
```

**Ação**

```text
Clicar em Sair
```

**Resultado Esperado**

```text
Retornar ao estado Deslogado
Tela de login exibida
```

---

# Critérios de Aceitação

- Apenas credenciais válidas devem permitir acesso.
- Credenciais inválidas devem manter o usuário fora do sistema.
- O logout deve retornar ao estado inicial.
- O sistema deve permitir recuperação após tentativa inválida.