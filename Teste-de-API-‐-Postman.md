<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Teste de API</h1><h2>Objetivo</h2><p>Validar os principais endpoints da API do NeyFinance, garantindo o correto funcionamento das operações de autenticação, cadastro, consulta, exclusão e segurança.</p><h2>Endpoints Testados</h2>
Método | Endpoint
-- | --
POST | /usuarios
POST | /usuarios/login
POST | /lancamentos
GET | /lancamentos/usuario/{id}
DELETE | /lancamentos/{id}

<h2>Resultado Geral</h2><ul><li><p>Testes executados: 6</p></li><li><p>Testes aprovados: 6</p></li><li><p>Testes reprovados: 0</p></li><li><p>Taxa de sucesso: 100%</p></li></ul><h2>Evidência da Automação</h2><p>Os testes também foram automatizados utilizando Robot Framework.</p><blockquote><p>Inserir captura da execução da suíte de testes no terminal.</p></blockquote></body></html><!--EndFragment-->
</body>
</html>