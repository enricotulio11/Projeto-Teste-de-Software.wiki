# Relatório de Execução de Teste — Listagem de Usuários por Administrador

## Teste

**API 07 — Admin lista usuários com autenticação válida**

## Responsável

Enrico Tulio

## Endpoint testado

```http
GET /usuarios
```

## Ambiente de testes

| Item | Valor |
|---|---|
| Ferramenta | Postman |
| Ambiente | Local |
| Base URL | `http://localhost:3000` |
| Método | GET |
| Endpoint | `/usuarios` |

## Caso de teste e evidência

### CT-API-07 — Admin lista usuários com token válido

**Resultado esperado:** `200 OK`.

**Resultado obtido:** `200 OK`.

**Status:** Aprovado.

**Test Results:** `5/5 Passed`.

## Evidência textual da resposta

```json
[
  {
    "id": "18469e1f-49b3-454e-9aaf-ea126cc0ca71",
    "nome": "Administrador",
    "cpf": "00000000000",
    "email": "admin@medagenda.local",
    "papel": "admin",
    "ativo": true,
    "bloqueado": false,
    "criadoEm": "2026-06-01T13:41:18.000Z"
  },
  {
    "id": "377e8f37-bfa5-43a0-87c7-169ad90b4f5",
    "nome": "Médico Padrão",
    "cpf": "11111111111",
    "email": "medico@medagenda.local",
    "papel": "medico",
    "ativo": true,
    "bloqueado": false
  }
]
```

## Resumo dos resultados

| Total de testes | Aprovados | Reprovados |
|---|---|---|
| 1 | 1 | 0 |

## Conclusão

O endpoint retornou `200 OK` e apresentou a lista de usuários cadastrados, incluindo o usuário administrador. O comportamento está de acordo com o esperado para acesso autenticado de administrador.
