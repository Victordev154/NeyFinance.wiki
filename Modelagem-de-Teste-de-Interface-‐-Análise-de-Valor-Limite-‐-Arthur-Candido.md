# Modelagem de Teste de Interface - Análise de Valor Limite

## Técnica Utilizada

Análise de Valor Limite

## Funcionalidade Testada

Tela de Cadastro de Usuários do NeyFinance

## Objetivo

Verificar o comportamento do formulário de cadastro quando valores próximos aos limites permitidos são informados nos campos.

---

## Campo Avaliado

### Senha

**Regra de Negócio:**
A senha deve possuir no mínimo 8 caracteres.

### Valores de Teste

| Caso | Quantidade de Caracteres | Resultado Esperado |
|--------|-------------------------|-------------------|
| VL01 | 7 | Rejeitar cadastro |
| VL02 | 8 | Permitir cadastro |
| VL03 | 9 | Permitir cadastro |

---

## Casos de Teste

### CT01 - Senha abaixo do limite

**Entrada**

- Nome: João Silva
- E-mail: joao@email.com
- Senha: 1234567

**Resultado Esperado**

Sistema deve exibir mensagem informando que a senha não atende aos requisitos mínimos.

---

### CT02 - Senha no limite mínimo

**Entrada**

- Nome: João Silva
- E-mail: joao@email.com
- Senha: 12345678

**Resultado Esperado**

Sistema deve permitir o cadastro.

---

### CT03 - Senha acima do limite mínimo

**Entrada**

- Nome: João Silva
- E-mail: joao@email.com
- Senha: 123456789

**Resultado Esperado**

Sistema deve permitir o cadastro.

---

## Critério de Aceitação

- Senhas com menos de 8 caracteres devem ser rejeitadas.
- Senhas com 8 caracteres ou mais devem ser aceitas.
- O sistema deve exibir mensagens de validação adequadas para entradas inválidas.