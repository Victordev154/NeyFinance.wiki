# Relatório de Teste de Interface de Usuário – Tabela de Decisão

## Objetivo

Validar a funcionalidade de login do sistema NeyFinance utilizando a técnica de Tabela de Decisão.

---

## Técnica Aplicada

Tabela de Decisão

---

## Casos de Teste Executados

| Caso | E-mail Cadastrado | Senha Correta | Resultado Esperado |
|--------|--------|--------|--------|
| CT01 | Sim | Sim | Login realizado |
| CT02 | Sim | Não | Login negado |
| CT03 | Não | Sim | Login negado |
| CT04 | Não | Não | Login negado |

---

## Resultado da Execução

### Resumo

```text
4 testes executados
4 aprovados
0 reprovados
```



---

## Evidências

### Terminal

<img width="1167" height="362" alt="image" src="https://github.com/user-attachments/assets/e5e5b565-6163-4bc7-9c88-742bd3122474" />


### Report

<img width="907" height="720" alt="image" src="https://github.com/user-attachments/assets/b4171dd4-6c39-49e7-8251-6d94b66eac60" />


### Log

<img width="1909" height="661" alt="image" src="https://github.com/user-attachments/assets/cbb74988-d51f-45a3-aeca-82cb1fb14a94" />


---

## Evidência de Falha (caso exista)

Descrever a falha encontrada.

Exemplo:

```text
CT03 falhou porque o sistema permitiu login para um usuário inexistente.
```

Adicionar:

- Screenshot da falha
- Trecho do log
- Resultado obtido

---

## Script Executado

Arquivo:

```text
teste-ui/login-tabela-decisao.robot
```

Link:

```text
https://github.com/SEU-USUARIO/NeyFinance/blob/main/teste-ui/login-tabela-decisao.robot
```

---

## Conclusão

O teste foi executado utilizando a técnica de Tabela de Decisão para validar as combinações possíveis de autenticação do sistema.