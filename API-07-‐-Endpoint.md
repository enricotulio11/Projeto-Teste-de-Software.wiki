# Documentação da API — Listagem de Usuários por Administrador

## Teste

**API 07 — Admin lista usuários com autenticação válida**

## Responsável

Enrico Tulio

## Endpoint

```http
GET /usuarios
```

## Descrição

Endpoint responsável por listar os usuários cadastrados no sistema. O acesso deve ser realizado por usuário autenticado com permissão administrativa.

## Requisição

### Headers

| Key | Value |
|---|---|
| Authorization | Bearer Token |

### Body

Não aplicável.

## Respostas

### 200 — Lista de usuários retornada com sucesso

```json
[
  {
    "id": "uuid",
    "nome": "Administrador",
    "cpf": "00000000000",
    "email": "admin@medagenda.local",
    "papel": "admin",
    "ativo": true,
    "bloqueado": false
  }
]
```

### 401 — Unauthorized

```json
{
  "message": "Unauthorized",
  "statusCode": 401
}
```
