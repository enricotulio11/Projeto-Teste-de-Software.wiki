# Modelagem de Teste de API — Acesso ao Dashboard sem Autenticação

## Teste

**API 03 — Acessar dashboard sem autenticação**

## Responsável

Arthur Rodrigues

## Endpoint

```http
GET /painel/resumo
```

## Técnica utilizada

Particionamento de equivalência.

## Objetivo da modelagem

Validar que uma rota protegida não pode ser acessada sem autenticação.

## Partições de equivalência

| Índice | Partição | Descrição | Resultado esperado |
|---|---|---|---|
| P1 | Sem autenticação | Requisição enviada sem Bearer Token | `401 Unauthorized` |
| P2 | Token válido | Requisição enviada com Bearer Token válido | Acesso autorizado |
| P3 | Token inválido | Requisição enviada com Bearer Token inválido | `401 Unauthorized` |

## Caso de teste selecionado

### CT-API-03 — Acesso ao dashboard sem token

Este caso cobre a partição **P1**, em que uma rota protegida é acessada sem token de autenticação.

## Dados de entrada

Não há body na requisição. A requisição é enviada sem header `Authorization`.

## Resultado esperado

```text
401 Unauthorized
```

A resposta deve indicar que o acesso não está autorizado.
