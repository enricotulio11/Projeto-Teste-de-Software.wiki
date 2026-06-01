# Relatório de Execução de Teste — Acesso ao Dashboard sem Autenticação

## Teste

**API 03 — Acessar dashboard sem autenticação**

## Responsável

Arthur Rodrigues

## Endpoint testado

```http
GET /painel/resumo
```

## Ambiente de testes

| Item | Valor |
|---|---|
| Ferramenta | Postman |
| Ambiente | Local |
| Base URL | `http://localhost:3000` |
| Método | GET |
| Endpoint | `/painel/resumo` |

## Caso de teste e evidência

### CT-API-03 — Acesso ao dashboard sem token

**Resultado esperado:** `401 Unauthorized`.

**Resultado obtido:** `401 Unauthorized`.

**Status:** Aprovado.

**Test Results:** `3/3 Passed`.

## Evidência textual da resposta

```json
{
  "message": "Unauthorized",
  "statusCode": 401
}
```

## Resumo dos resultados

| Total de testes | Aprovados | Reprovados |
|---|---|---|
| 1 | 1 | 0 |

## Conclusão

A API bloqueou corretamente o acesso ao painel sem autenticação. O comportamento está de acordo com o esperado para rotas protegidas.
