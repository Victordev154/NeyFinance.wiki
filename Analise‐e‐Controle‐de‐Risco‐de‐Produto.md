## Tabela FMEA

| Função | Modo de Falha | Efeito | Causa | S | O | D | RPN | Ação |
|--------|--------------|--------|-------|---|---|---|-----|------|
| Criar transação | Não salva | Perda de dados | Erro na API | 9 | 5 | 4 | 180 | Teste de API |
| Criar transação | Valor incorreto | Dados errados | Falta de validação | 8 | 6 | 5 | 240 | Teste de validação |
| Login | Não autentica | Usuário não acessa | Erro backend | 9 | 4 | 3 | 108 | Teste de autenticação |
| Listagem | Não carrega dados | Usuário não vê info | Falha banco | 7 | 5 | 4 | 140 | Teste de consulta |
| Exclusão | Deleta errado | Perda indevida | Bug lógica | 10 | 3 | 6 | 180 | Teste de exclusão |

