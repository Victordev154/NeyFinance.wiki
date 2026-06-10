# Análise de Caixa Branca (analise de borda)

Este documento apresenta a análise estrutural do código-fonte do backend do NeyFinance, aplicando conceitos de cobertura de código para garantir a integridade dos fluxos lógicos internos.

---

## 1. Fluxo Alvo da Análise
Para esta análise estrutural, focamos no método de validação de regras de negócio dentro do serviço de transações (`LancamentoService.java`), que decide se uma movimentação financeira é válida ou deve ser rejeitada.

O algoritmo interno segue a seguinte lógica estrutural:

```java
public void validarLancamento(LancamentoDTO dados) {
    // Caminho 1: Valida se o valor é nulo ou negativo
    if (dados.getValor() == null || dados.getValor() <= 0) {
        throw new ValidacaoException("Valor do lançamento incorreto.");
    }
    
    // Caminho 2: Valida obrigatoriedade da categoria para despesas
    if (dados.getTipo() == TipoLancamento.DESPESA && dados.getCategoria() == null) {
        throw new ValidacaoException("Categoria é obrigatória para despesas.");
    }
    
    // Caminho 3: Fluxo de Sucesso
    salvarNoBanco(dados);
}