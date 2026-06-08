# Teste de Interface

## Objetivo

Validar o funcionamento da interface do sistema NeyFinance, garantindo que os usuários consigam realizar suas operações de forma correta, intuitiva e segura.

## Escopo do Teste

Os testes tiveram como foco:

- Autenticação de usuários;
- Cadastro de lançamentos;
- Consulta de lançamentos;
- Exclusão de lançamentos;
- Controle de acesso.

## CT-001 – Login de Usuário

### Objetivo
Validar o acesso ao sistema utilizando credenciais válidas.

### Pré-condições

- Usuário previamente cadastrado.
- Aplicação em execução.

### Passos Executados

1. Acessar a tela de login.
2. Informar e-mail válido.
3. Informar senha válida.
4. Realizar autenticação.

### Resultado Esperado

- Usuário autenticado.
- Token JWT gerado.

### Resultado Obtido

✅ Usuário autenticado com sucesso.

### Status

Aprovado

---

## CT-002 – Cadastro de Lançamento

### Objetivo

Validar o cadastro de uma receita financeira.

### Dados Utilizados

| Campo | Valor |
|---------|---------|
| Descrição | Salário Junho |
| Valor | 5000,00 |
| Tipo | Receita |
| Categoria | Salário |
| Data | 01/06/2025 |

### Resultado Esperado

- Registro criado com sucesso.
- Código HTTP 200.

### Resultado Obtido

✅ Lançamento cadastrado.

### Status

Aprovado

---

## CT-003 – Consulta de Lançamentos

### Resultado Esperado

- Retornar lista de lançamentos.
- Código HTTP 200.

### Resultado Obtido

✅ Lista retornada corretamente.

### Status

Aprovado

---

## CT-004 – Exclusão de Lançamento

### Resultado Esperado

- Exclusão do registro.
- Código HTTP 204.

### Resultado Obtido

✅ Exclusão realizada com sucesso.

### Status

Aprovado

---

## CT-005 – Controle de Acesso

### Cenário

Tentativa de acesso sem Token JWT.

### Resultado Esperado

- Retorno HTTP 403.

### Resultado Obtido

✅ Acesso bloqueado.

### Status

Aprovado

## Resumo da Execução

| Caso de Teste | Resultado |
|---------------|------------|
| CT-001 | ✅ Aprovado |
| CT-002 | ✅ Aprovado |
| CT-003 | ✅ Aprovado |
| CT-004 | ✅ Aprovado |
| CT-005 | ✅ Aprovado |

## Resultado Geral

| Métrica | Valor |
|----------|--------|
| Testes Executados | 5 |
| Testes Aprovados | 5 |
| Testes Reprovados | 0 |
| Taxa de Sucesso | 100% |

## Evidências

### Execução Automatizada com Robot Framework

Os testes foram automatizados utilizando Robot Framework para validação dos principais fluxos da API.

**Resultado:**

- 5 testes executados
- 5 testes aprovados
- 0 falhas encontradas
- 100% de sucesso

<img width="601" height="293" alt="Captura de tela 2026-06-08 133651" src="https://github.com/user-attachments/assets/d054f861-6a5a-4844-8582-f18424a36d47" />
