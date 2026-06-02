# Relatório de Execução de Teste — Cadastro com Senhas Diferentes

## Teste

**API 06 — Cadastro com senhas diferentes**

## Responsável

Arthur Silva

## Endpoint testado

```http
POST /autenticacao/cadastro
```

## Ambiente de testes

| Item | Valor |
|---|---|
| Ferramenta | Postman |
| Ambiente | Local |
| Base URL | `http://localhost:3000` |
| Método | POST |
| Endpoint | `/autenticacao/cadastro` |

## Caso de teste e evidência

### CT-API-06 — Cadastro com senha e confirmação de senha diferentes

**Resultado esperado:** `400 Bad Request`.

**Resultado obtido:** `400 Bad Request`.

**Status:** Aprovado com observação.

**Test Results:** `2/2 Passed`.

## Evidência textual da resposta

```json
{
  "message": [
    "property confirmarSenha should not exist"
  ],
  "error": "Bad Request",
  "statusCode": 400
}
```

## Observação

Embora o caso de interface trate a validação de senhas diferentes, no endpoint de API o campo `confirmarSenha` não faz parte do contrato da requisição. Ao enviar esse campo, a API retornou `400 Bad Request`, impedindo o cadastro. Portanto, o comportamento de bloqueio foi observado, mas a validação específica de comparação entre senha e confirmação ocorre na interface.

## Resumo dos resultados

| Total de testes | Aprovados | Reprovados |
|---|---|---|
| 1 | 1 | 0 |

## Conclusão

A API rejeitou a requisição com campo não permitido e impediu o cadastro inválido, retornando `400 Bad Request`.
