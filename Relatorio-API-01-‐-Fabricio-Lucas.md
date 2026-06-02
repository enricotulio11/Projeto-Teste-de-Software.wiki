# Relatório de Execução de Teste — Login com Credenciais Válidas

## Teste

**API 01 — Login com credenciais válidas**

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

### CT-API-01 — Login com credenciais válidas

**Resultado esperado:** `200 OK`.

**Resultado obtido:** `200 OK`.

**Status:** Aprovado.

**Test Results:** `4/4 Passed`.

## Evidência textual da resposta

```json
{
  "accessToken": "jwt_token_retornado",
  "usuario": {
    "id": "18469e1f-49b3-454e-9aaf-ea126cc0ca71",
    "nome": "Administrador",
    "cpf": "00000000000",
    "email": "admin@medagenda.local",
    "papel": "admin",
    "ativo": true,
    "bloqueado": false
  }
}
```

## Resumo dos resultados

| Total de testes | Aprovados | Reprovados |
|---|---|---|
| 1 | 1 | 0 |

## Conclusão

O endpoint apresentou conformidade com o comportamento esperado. Ao receber credenciais válidas, a API retornou `200 OK`, gerou um `accessToken` e retornou os dados do usuário autenticado.
