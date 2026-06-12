# Modelagem de Teste de API – Análise de Valor Limite

## Objetivo

Validar os limites aceitos pelo endpoint de cadastro de usuários, garantindo que o sistema trate corretamente valores mínimos, máximos e fora dos limites estabelecidos.

---

## Técnica Utilizada

### Análise de Valor Limite

A técnica de Análise de Valor Limite verifica o comportamento do sistema em torno dos limites válidos e inválidos dos dados de entrada.

---

## Endpoint Testado

```http
POST /api/usuarios
```

---

## Regra de Negócio

O campo **nome** deve possuir entre **3 e 100 caracteres**.

---

## Casos de Teste

| ID | Quantidade de Caracteres | Classe | Resultado Esperado |
|----|-------------------------|---------|-------------------|
| CT01 | 2 | Abaixo do limite | 400 Bad Request |
| CT02 | 3 | Limite inferior | 201 Created |
| CT03 | 4 | Acima do limite inferior | 201 Created |
| CT04 | 99 | Abaixo do limite superior | 201 Created |
| CT05 | 100 | Limite superior | 201 Created |
| CT06 | 101 | Acima do limite | 400 Bad Request |

---

## Massa de Teste

### CT01

```json
{
  "nome": "AB"
}
```

### CT02

```json
{
  "nome": "ABC"
}
```

### CT05

```json
{
  "nome": "AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA"
}
```

### CT06

```json
{
  "nome": "AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA"
}
```

---

## Critérios de Aceitação

- O sistema deve aceitar nomes entre 3 e 100 caracteres.
- O sistema deve rejeitar nomes com menos de 3 caracteres.
- O sistema deve rejeitar nomes com mais de 100 caracteres.

---

## Resultado Esperado

A API deve validar corretamente os limites definidos para o campo nome, retornando sucesso apenas para valores dentro da faixa permitida.