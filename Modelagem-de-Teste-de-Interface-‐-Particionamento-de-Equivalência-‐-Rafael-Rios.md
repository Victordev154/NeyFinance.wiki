# Modelagem de Teste de Interface - Particionamento de Equivalência

## Técnica Utilizada

### Particionamento de Equivalência

A técnica de Particionamento de Equivalência consiste em dividir as entradas possíveis em classes válidas e inválidas, reduzindo a quantidade de testes necessários e mantendo uma boa cobertura dos cenários.

---

## Funcionalidade Testada

### Tela de Login

A tela de login permite que usuários autenticados acessem o sistema NeyFinance por meio de e-mail e senha.

---

## Classes de Equivalência

| Classe | Tipo | Descrição |
|----------|----------|-------------|
| CE01 | Válida | E-mail e senha corretos |
| CE02 | Inválida | E-mail inexistente |
| CE03 | Inválida | Senha incorreta |
| CE04 | Inválida | E-mail vazio |
| CE05 | Inválida | Senha vazia |
| CE06 | Inválida | E-mail em formato inválido |

---

## Casos de Teste

| ID | Cenário | Dados de Entrada | Resultado Esperado |
|----|----------|------------------|-------------------|
| CT001 | Login válido | E-mail e senha corretos | Acesso ao sistema |
| CT002 | E-mail inexistente | E-mail não cadastrado | Mensagem de erro |
| CT003 | Senha incorreta | Senha inválida | Mensagem de erro |
| CT004 | E-mail vazio | Campo e-mail vazio | Validação obrigatória |
| CT005 | Senha vazia | Campo senha vazio | Validação obrigatória |
| CT006 | E-mail inválido | Formato incorreto | Validação de formato |

---

## Critérios de Aprovação

- O sistema deve permitir acesso apenas com credenciais válidas.
- Os campos obrigatórios devem ser validados.
- O sistema deve exibir mensagens claras para erros de autenticação.
- O formato do e-mail deve ser validado antes do envio.

---

## Justificativa da Técnica

A técnica de Particionamento de Equivalência foi utilizada para reduzir a quantidade de cenários necessários, agrupando entradas com comportamentos semelhantes em classes válidas e inválidas.

---

## Resultado Esperado

A interface deve permitir o acesso apenas para usuários válidos e apresentar mensagens adequadas para entradas incorretas ou incompletas.