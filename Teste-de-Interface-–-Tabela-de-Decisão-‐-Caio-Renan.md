# Modelagem de Teste de Interface – Tabela de Decisão

## Funcionalidade
Cadastro de Usuário

## Técnica Utilizada
Tabela de Decisão

## Regras

| Condição / Regra | CT01 | CT02 | CT03 | CT04 |
|------------------|------|------|------|------|
| Nome preenchido | S | N | S | S |
| Email válido | S | S | N | S |
| Senha válida (>=6) | S | S | S | N |
| Cadastro realizado | S | N | N | N |

## Casos de Teste

### CT01 – Cadastro válido

Nome: João Silva

Email: joao@teste.com

Senha: 123456

Resultado esperado: Cadastro realizado com sucesso.

### CT02 – Nome vazio

Nome: vazio

Email: joao@teste.com

Senha: 123456

Resultado esperado: Nome obrigatório.

### CT03 – Email inválido

Nome: João Silva

Email: joaoteste.com

Senha: 123456

Resultado esperado: Email inválido.

### CT04 – Senha inválida

Nome: João Silva

Email: joao@teste.com

Senha: 123

Resultado esperado: Senha inválida.