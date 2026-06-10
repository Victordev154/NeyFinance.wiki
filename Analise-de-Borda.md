## Técnica Aplicada: Análise de Valor Limite 

Aplicamos o critério de Borda para analisar as fronteiras e classes do campo `Valor` da transação (Regra: Valor deve ser estritamente maior que zero, `> 0`).

### 1. Definição dos Pontos de Borda
* **On (Na Fronteira):** R$ 0,00 (Valor limite exato da regra)
* **Off (Lado de Fora):** -R$ 0,01 (Valor imediatamente abaixo da fronteira)
* **In (Lado de Dentro):** R$ 0,01 (Valor imediatamente acima da fronteira)

### 2. Tabela de Análise de Classes e Limites (Padrão Borda)

| Caso de Teste | Valor de Entrada | Ponto de Borda | Classe de Equivalência | Comportamento Esperado | Status HTTP |
| :--- | :--- | :---: | :--- | :--- | :---: |
| **CT-BVA-01** | -R$ 100,00 | - | Classe Inválida (Negativos) | Sistema recusa a transação | 400 Bad Request |
| **CT-BVA-02** | -R$ 0,01 | **Off** | Limite Externo Inválido | Sistema recusa a transação | 400 Bad Request |
| **CT-BVA-03** | R$ 0,00 | **On** | Linha da Fronteira Inválida | Sistema recusa a transação | 400 Bad Request |
| **CT-BVA-04** | R$ 0,01 | **In** | Limite Interno Válido | Transação criada com sucesso | 201 Created |
| **CT-BVA-05** | R$ 250,00 | - | Classe Válida (Positivos) | Transação criada com sucesso | 201 Created |