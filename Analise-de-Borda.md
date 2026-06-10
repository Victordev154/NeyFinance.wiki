## Técnica Aplicada: Análise de Valor Limite (Critério de Borda, 2001)

Aplicamos o critério de Borba (2001) para a análise das fronteiras (bordas) do campo `Valor` da transação, mapeando os pontos exatos de transição de estado do sistema (limite igual a R$ 0,00).

### Matriz de Valores Limites (Borda)

| Caso de Teste | Valor Exato | Classificação (Borda) | Classe de Equivalência | Resultado Esperado |
| :--- | :--- | :---: | :--- | :--- |
| **CT-BVA-01** | -R$ 0,01 | **Off (Out)** | Fora do Limite (Inválido) | Erro: Valor inválido (HTTP 400) |
| **CT-BVA-02** | R$ 0,00 | **On** | Na Fronteira (Inválido) | Erro: Valor inválido (HTTP 400) |
| **CT-BVA-03** | R$ 0,01 | **In** | Dentro do Limite (Válido) | Transação criada com sucesso (HTTP 201) |