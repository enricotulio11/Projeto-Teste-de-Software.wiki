# Relatório de Execução de Teste — Login com Senha Incorreta

## Teste

**API 02 — Login com senha incorreta**

## Responsável

Fabricio Lucas

## Endpoint testado

```http
POST /autenticacao/login
```

## Ambiente de testes

| Item | Valor |
|---|---|
| Ferramenta | Postman |
| Ambiente | Local |
| Base URL | `http://localhost:3000` |
| Método | POST |
| Endpoint | `/autenticacao/login` |

## Caso de teste e evidência

### CT-API-02 — Login com senha incorreta

**Resultado esperado:** `401 Unauthorized`.

**Resultado obtido:** `401 Unauthorized`.

**Status:** Aprovado.

**Test Results:** `3/3 Passed`.

## Evidência textual da resposta

```json
{
  "message": "Credenciais inválidas",
  "error": "Unauthorized",
  "statusCode": 401
}
```

## Resumo dos resultados

| Total de testes | Aprovados | Reprovados |
|---|---|---|
| 1 | 1 | 0 |

## Conclusão

O endpoint apresentou conformidade com o comportamento esperado. Ao receber senha incorreta, a API retornou `401 Unauthorized`, informou credenciais inválidas e não retornou `accessToken`.
