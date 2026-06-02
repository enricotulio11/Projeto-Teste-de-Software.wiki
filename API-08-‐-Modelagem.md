# Modelagem de Teste de API — Dashboard sem Token após Logout

## Teste

**API 08 — Dashboard sem token após logout**

## Responsável

Enrico Tulio

## Endpoint

```http
GET /painel/resumo
```

## Técnica utilizada

Tabela de decisão.

## Objetivo da modelagem

Validar que, após o usuário estar sem token de autenticação, o acesso a uma rota protegida é bloqueado.

Este caso representa, no nível da API, o comportamento esperado após logout no frontend: sem token, o usuário não deve acessar áreas protegidas.

## Tabela de decisão

| Regra | Condições | Resultado esperado |
|---|---|---|
| R1 | Token enviado = Sim; Token válido = Sim; Usuário autenticado = Sim | Acesso autorizado |
| R2 | Token enviado = Não | `401 Unauthorized` |
| R3 | Token enviado = Sim; Token válido = Não | `401 Unauthorized` |

## Caso de teste selecionado

### CT-API-08 — Acesso ao dashboard sem token

Este caso cobre a regra **R2**, em que a requisição é enviada sem Bearer Token.

## Dados de entrada

Não há body na requisição. A requisição é enviada sem header `Authorization`.

## Resultado esperado

```text
401 Unauthorized
```

A resposta deve indicar que o acesso não está autorizado.
