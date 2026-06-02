# Documentação da API — Cadastro com Campos Válidos

## Teste

**API 05 — Cadastro com todos os campos válidos**

## Responsável

Arthur Silva

## Endpoint

```http
POST /autenticacao/cadastro
```

## Descrição

Endpoint responsável por cadastrar novos usuários no sistema MedAgenda.

## Requisição

### Headers

| Key | Value |
|---|---|
| Content-Type | application/json |

### Body

```json
{
  "nome": "Usuario Teste API",
  "cpf": "98765432109",
  "email": "usuario.teste.api09@email.com",
  "senha": "123456"
}
```

## Respostas

### 201 — Usuário cadastrado com sucesso

```json
{
  "id": "uuid",
  "nome": "Usuario Teste API",
  "cpf": "98765432109",
  "email": "usuario.teste.api09@email.com",
  "papel": "paciente",
  "ativo": true,
  "bloqueado": false
}
```

### 409 — CPF ou e-mail já cadastrado

```json
{
  "message": "CPF ou e-mail já cadastrado",
  "error": "Conflict",
  "statusCode": 409
}
```

### 400 — Dados inválidos

A API pode retornar `400 Bad Request` quando campos obrigatórios estiverem ausentes ou inválidos.
