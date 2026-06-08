# Teste de API

## Objetivo

Validar os principais endpoints da API do NeyFinance, garantindo o correto funcionamento das operações de autenticação, cadastro, consulta, exclusão e segurança.

## Endpoints Testados

| Método | Endpoint |
|---------|----------|
| POST | /usuarios |
| POST | /usuarios/login |
| POST | /lancamentos |
| GET | /lancamentos/usuario/{id} |
| DELETE | /lancamentos/{id} |

## Casos de Teste

### CT-001 – Cadastro de Usuário

**Objetivo:** Validar o cadastro de novos usuários.

**Resultado Esperado:** Usuário criado com sucesso (HTTP 200).

**Resultado Obtido:** ✅ Aprovado.

**Evidência:** Inserir imagem do Postman.

---

### CT-002 – Login de Usuário

**Objetivo:** Validar autenticação e geração do Token JWT.

**Resultado Esperado:** Retorno do token e HTTP 200.

**Resultado Obtido:** ✅ Aprovado.

**Evidência:** Inserir imagem do Postman.

---

### CT-003 – Cadastro de Lançamento

**Objetivo:** Validar o cadastro de receitas e despesas.

**Resultado Esperado:** Registro salvo com sucesso (HTTP 200).

**Resultado Obtido:** ✅ Aprovado.

**Evidência:** Inserir imagem do Postman.

---

### CT-004 – Consulta de Lançamentos

**Objetivo:** Validar a listagem dos lançamentos cadastrados.

**Resultado Esperado:** Retorno de registros do usuário (HTTP 200).

**Resultado Obtido:** ✅ Aprovado.

**Evidência:** Inserir imagem do Postman.

---

### CT-005 – Exclusão de Lançamento

**Objetivo:** Validar a remoção de registros.

**Resultado Esperado:** Exclusão realizada (HTTP 204).

**Resultado Obtido:** ✅ Aprovado.

**Evidência:** Inserir imagem do Postman.

---

### CT-006 – Segurança

**Objetivo:** Validar acesso sem autenticação.

**Resultado Esperado:** Bloqueio da operação (HTTP 403).

**Resultado Obtido:** ✅ Aprovado.

**Evidência:** Inserir imagem do Postman.

## Resumo dos Testes

| Caso de Teste | Resultado |
|---------------|------------|
| CT-001 | ✅ Aprovado |
| CT-002 | ✅ Aprovado |
| CT-003 | ✅ Aprovado |
| CT-004 | ✅ Aprovado |
| CT-005 | ✅ Aprovado |
| CT-006 | ✅ Aprovado |

## Resultado Geral

- Testes executados: 6
- Testes aprovados: 6
- Testes reprovados: 0
- Taxa de sucesso: 100%

## Evidência da Automação

Os testes também foram automatizados utilizando Robot Framework.

### Resultado da Execução

- 5 testes executados
- 5 testes aprovados
- 0 falhas encontradas
- Taxa de sucesso: 100%

### Evidência

### /usuarios
<img width="955" height="430" alt="Captura de tela 2026-06-08 135842" src="https://github.com/user-attachments/assets/d9ad70e6-1814-47a0-be89-fc4e6004c810" />

### /auth/login
<img width="954" height="427" alt="Captura de tela 2026-06-08 135900" src="https://github.com/user-attachments/assets/7b58e1ed-6250-4617-9873-030bc85781d9" />

### /lancamentos
<img width="958" height="423" alt="Captura de tela 2026-06-08 135942" src="https://github.com/user-attachments/assets/df6218ff-6ded-4999-bf17-d89edcdcb4c0" />

### /listen
<img width="954" height="426" alt="Captura de tela 2026-06-08 135958" src="https://github.com/user-attachments/assets/1282cac9-3269-47b1-9d66-2547598cfbd8" />

### /delete
<img width="957" height="421" alt="Captura de tela 2026-06-08 140011" src="https://github.com/user-attachments/assets/af79fb72-29aa-4fb6-91e2-b9c9133865d6" />
### 