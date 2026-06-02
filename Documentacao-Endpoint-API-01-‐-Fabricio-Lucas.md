# Documentação da API — Login com Credenciais Válidas

## Teste

**API 01 — Login com credenciais válidas**

## Responsável

Fabricio Lucas

## Endpoint

```http
POST /autenticacao/login
```

## Descrição

Endpoint responsável por autenticar usuários no sistema MedAgenda utilizando CPF e senha.

## Requisição

### Headers

| Key | Value |
|---|---|
| Content-Type | application/json |

### Body

```json
{
  "cpf": "00000000000",
  "senha": "111111"
}
```

## Respostas

### 200 — Login realizado com sucesso

```json
{
  "accessToken": "jwt_token",
  "usuario": {
    "id": "uuid",
    "nome": "Administrador",
    "cpf": "00000000000",
    "email": "admin@medagenda.local",
    "papel": "admin",
    "ativo": true,
    "bloqueado": false
  }
}
```

### 401 — Credenciais inválidas

```json
{
  "message": "Credenciais inválidas",
  "error": "Unauthorized",
  "statusCode": 401
}
```
