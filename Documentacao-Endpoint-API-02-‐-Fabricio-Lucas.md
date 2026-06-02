# Documentação da API — Login com Senha Incorreta

## Teste

**API 02 — Login com senha incorreta**

## Responsável

Fabricio Lucas

## Endpoint

```http
POST /autenticacao/login
```

## Descrição

Endpoint responsável por autenticar usuários. Quando a senha informada não corresponde ao CPF cadastrado, o acesso deve ser negado.

## Requisição

### Headers

| Key | Value |
|---|---|
| Content-Type | application/json |

### Body

```json
{
  "cpf": "00000000000",
  "senha": "senhaerrada"
}
```

## Respostas

### 401 — Credenciais inválidas

```json
{
  "message": "Credenciais inválidas",
  "error": "Unauthorized",
  "statusCode": 401
}
```

### 200 — Login realizado com sucesso

```json
{
  "accessToken": "jwt_token",
  "usuario": {
    "id": "uuid",
    "nome": "Administrador",
    "cpf": "00000000000",
    "email": "admin@medagenda.local",
    "papel": "admin"
  }
}
```
