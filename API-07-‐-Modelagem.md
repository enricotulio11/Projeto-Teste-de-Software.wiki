# Modelagem de Teste de API — Listagem de Usuários por Administrador

## Teste

**API 07 — Admin lista usuários com autenticação válida**

## Responsável

Enrico Tulio

## Endpoint

```http
GET /usuarios
```

## Técnica utilizada

Tabela de decisão.

## Objetivo da modelagem

Validar que apenas um usuário autenticado com token válido de administrador consegue acessar a listagem de usuários.

## Tabela de decisão

| Regra | Condições | Resultado esperado |
|---|---|---|
| R1 | Token enviado = Sim; Token válido = Sim; Usuário administrador = Sim | Listar usuários |
| R2 | Token enviado = Não | `401 Unauthorized` |
| R3 | Token enviado = Sim; Token válido = Não | `401 Unauthorized` |

## Caso de teste selecionado

### CT-API-07 — Admin lista usuários com token válido

Este caso cobre a regra **R1**, em que o usuário administrador envia um Bearer Token válido.

## Dados de entrada

Não há body na requisição. A requisição é enviada com Bearer Token de administrador.

## Resultado esperado

```text
200 OK
```

A resposta deve retornar uma lista de usuários cadastrados no sistema.
