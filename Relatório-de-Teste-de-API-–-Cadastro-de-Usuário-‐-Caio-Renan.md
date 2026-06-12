# Relatório de Teste de API – Cadastro de Usuário

## Informações Gerais

| Item | Valor |
|--------|--------|
| Projeto | NeyFinance |
| Tipo de Teste | API |
| Ferramenta | Postman |
| Endpoint | POST /usuarios |
| Data da Execução | 12/06/2026 |

## Casos Executados

| Caso | Descrição | Resultado Esperado | Resultado Obtido | Status |
|--------|--------|--------|--------|--------|
| CT01 | Cadastro válido | Usuário criado | Usuário criado | Aprovado |
| CT02 | Nome vazio | Erro de validação | Erro de validação | Aprovado |
| CT03 | Email inválido | Erro de validação | Erro de validação | Aprovado |
| CT04 | Senha curta | Erro de validação | Erro de validação | Aprovado |

## Evidências

### Requisição

```json
{
  "nome": "João Silva",
  "email": "joao@teste.com",
  "senha": "123456"
}
```

### Resposta

```json
{
  "id": 1,
  "nome": "João Silva",
  "email": "joao@teste.com"
}
```

## Conclusão

Os testes executados validaram o comportamento esperado do endpoint de cadastro de usuários.

Em caso de falha, as evidências da requisição e da resposta devem ser registradas nesta página para análise.