# Documentação da API — Cadastro com Senhas Diferentes

## Teste

**API 06 — Cadastro com senhas diferentes**

## Responsável

Arthur Silva

## Endpoint

```http
POST /autenticacao/cadastro
```

## Descrição

Endpoint responsável pelo cadastro de novos usuários. O contrato da API aceita os campos `nome`, `cpf`, `email` e `senha`. O campo `confirmarSenha` não pertence ao contrato da requisição.

## Requisição

### Headers

| Key | Value |
|---|---|
| Content-Type | application/json |

### Body

```json
{
  "nome": "Usuario Senha Diferente API",
  "cpf": "98765432112",
  "email": "usuario.senha.diferente12@email.com",
  "senha": "123456",
  "confirmarSenha": "654321"
}
```

## Respostas

### 400 — Campo não permitido

```json
{
  "message": [
    "property confirmarSenha should not exist"
  ],
  "error": "Bad Request",
  "statusCode": 400
}
```

### 201 — Usuário cadastrado com sucesso

Quando a requisição é enviada apenas com os campos aceitos e dados válidos:

```json
{
  "id": "uuid",
  "nome": "Usuario Teste API",
  "cpf": "98765432109",
  "email": "usuario.teste.api09@email.com",
  "papel": "paciente",
  "ativo": true
}
```
