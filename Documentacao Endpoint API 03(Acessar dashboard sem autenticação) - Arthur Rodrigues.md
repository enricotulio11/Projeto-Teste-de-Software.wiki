# Documentação da API — Acesso ao Dashboard sem Autenticação

## Teste

**API 03 — Acessar dashboard sem autenticação**

## Responsável

Arthur Rodrigues

## Endpoint

```http
GET /painel/resumo
```

## Descrição

Endpoint responsável por retornar dados resumidos do painel do usuário autenticado. Por ser uma rota protegida, exige autenticação por Bearer Token.

## Requisição

### Headers

Neste caso de teste, o header de autenticação não é enviado.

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
