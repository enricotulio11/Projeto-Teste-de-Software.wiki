# Documentação da API — Dashboard sem Token após Logout

## Teste

**API 08 — Dashboard sem token após logout**

## Responsável

Enrico Tulio

## Endpoint

```http
GET /painel/resumo
```

## Descrição

Endpoint responsável por retornar dados do painel. Por ser uma rota protegida, deve exigir autenticação.

## Requisição

### Headers

Para este caso de teste, a requisição foi enviada sem token.

| Key | Value |
|---|---|
| Authorization | Não enviado |

### Body

Não aplicável.

## Respostas

### 401 — Unauthorized

```json
{
  "message": "Unauthorized",
  "statusCode": 401
}
```

### 200 — Acesso autorizado

Quando a requisição é enviada com token válido, o endpoint pode retornar dados do painel.
