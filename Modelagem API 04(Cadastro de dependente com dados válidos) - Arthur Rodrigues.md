# Modelagem de Teste de API — Cadastro de Dependente

## Teste

**API 04 — Gerenciar dependentes: adicionar novo dependente**

## Responsável

Arthur Rodrigues

## Endpoint

```http
POST /dependentes
```

## Técnica utilizada

Particionamento de equivalência.

## Objetivo da modelagem

Validar que um dependente pode ser cadastrado quando a requisição possui autenticação válida e dados obrigatórios corretos.

## Partições de equivalência

| Índice | Partição | Descrição | Resultado esperado |
|---|---|---|---|
| P1 | Dados válidos com autenticação | Token válido e dados válidos do dependente | `201 Created` |
| P2 | Sem autenticação | Requisição sem Bearer Token | `401 Unauthorized` |
| P3 | `usuarioId` inválido | Campo `usuarioId` ausente ou fora do formato UUID | `400 Bad Request` |
| P4 | CPF duplicado | CPF já cadastrado para dependente | Erro de validação ou conflito |

## Caso de teste selecionado

### CT-API-04 — Cadastro de dependente com dados válidos

Este caso cobre a partição **P1**, em que a requisição possui autenticação válida e os dados obrigatórios do dependente foram preenchidos corretamente.

## Dados de entrada

```json
{
  "nome": "Dependente Teste API",
  "cpf": "32165498700",
  "dataNascimento": "2015-05-10",
  "parentesco": "filho",
  "usuarioId": "18469e1f-49b3-454e-9aaf-ea126cc0ca71"
}
```

## Resultado esperado

```text
201 Created
```

A resposta deve retornar os dados do dependente cadastrado.
