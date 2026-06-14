# Técnica Aplicada: Análise de Valor Limite (BVA)

## Funcionalidade Testada

Cadastro de transações financeiras.

## Regra de Negócio

O campo **Valor** deve receber apenas valores **maiores que zero (Valor > 0)**.

---

# 1. Partições de Equivalência e Limites

Antes de aplicar a Análise de Valor Limite, identificamos as partições de equivalência e seus limites.

| Partição | Faixa de Valores | Limite Inferior | Limite Superior | Situação |
|-----------|-----------|-----------|-----------|-----------|
| P1 | Valores menores que 0 | -∞ | -0,01 | Inválida |
| P2 | Valor igual a 0 | 0,00 | 0,00 | Inválida |
| P3 | Valores maiores que 0 | 0,01 | +∞ | Válida |

---

# 2. Pontos de Borda Identificados

Considerando a transição entre as classes inválidas e válidas:

| Ponto | Valor |
|---------|---------|
| Off (fora da fronteira) | -0,01 |
| On (na fronteira) | 0,00 |
| In (dentro da fronteira) | 0,01 |

---

# 3. Casos de Teste Derivados da BVA

| Caso de Teste | Valor Informado | Classe | Resultado Esperado | Status HTTP |
|-----------|-----------|-----------|-----------|-----------|
| CT-BVA-01 | -100,00 | P1 | Sistema deve rejeitar a transação | 400 Bad Request |
| CT-BVA-02 | -0,01 | P1 (Off) | Sistema deve rejeitar a transação | 400 Bad Request |
| CT-BVA-03 | 0,00 | P2 (On) | Sistema deve rejeitar a transação | 400 Bad Request |
| CT-BVA-04 | 0,01 | P3 (In) | Sistema deve cadastrar a transação | 201 Created |
| CT-BVA-05 | 250,00 | P3 | Sistema deve cadastrar a transação | 201 Created |

---

# Detalhamento dos Casos de Teste

## CT-BVA-01 – Valor Negativo

**Entrada**

```json
{
  "valor": -100.00
}
```

**Resultado Esperado**

```text
Transação rejeitada.
```

---

## CT-BVA-02 – Limite Inferior Externo (Off)

**Entrada**

```json
{
  "valor": -0.01
}
```

**Resultado Esperado**

```text
Transação rejeitada.
```

---

## CT-BVA-03 – Valor na Fronteira (On)

**Entrada**

```json
{
  "valor": 0.00
}
```

**Resultado Esperado**

```text
Transação rejeitada.
```

---

## CT-BVA-04 – Limite Interno Válido (In)

**Entrada**

```json
{
  "valor": 0.01
}
```

**Resultado Esperado**

```text
Transação cadastrada com sucesso.
```

---

## CT-BVA-05 – Valor Positivo Válido

**Entrada**

```json
{
  "valor": 250.00
}
```

**Resultado Esperado**

```text
Transação cadastrada com sucesso.
```

---

# Conclusão

A técnica de Análise de Valor Limite foi aplicada utilizando as partições de equivalência identificadas para o campo **Valor**, avaliando especificamente os pontos de transição entre entradas válidas e inválidas para garantir que a API implemente corretamente a regra de negócio.