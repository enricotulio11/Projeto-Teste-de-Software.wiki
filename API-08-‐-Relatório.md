# Relatório de Execução de Teste — Dashboard sem Token após Logout

## Teste

**API 08 — Dashboard sem token após logout**

## Responsável

Enrico Tulio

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

### CT-API-08 — Acesso ao dashboard sem token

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

A API bloqueou corretamente o acesso ao dashboard sem token de autenticação. Esse comportamento representa, no nível da API, o estado após logout, no qual o usuário não deve acessar áreas protegidas.
