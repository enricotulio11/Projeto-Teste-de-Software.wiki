# Documentação da API — Cadastro de Dependente

## Teste

**API 04 — Gerenciar dependentes: adicionar novo dependente**

## Responsável

Arthur Rodrigues

## Endpoint

```http
POST /dependentes
```

## Descrição

Endpoint responsável por cadastrar um novo dependente vinculado a um usuário responsável.

## Requisição

### Headers

| Key | Value |
|---|---|
| Content-Type | application/json |
| Authorization | Bearer Token |

### Body

```json
{
  "nome": "Dependente Teste API",
  "cpf": "32165498700",
  "dataNascimento": "2015-05-10",
  "parentesco": "filho",
  "usuarioId": "18469e1f-49b3-454e-9aaf-ea126cc0ca71"
}
```

## Respostas

### 201 — Dependente criado com sucesso

```json
{
  "id": "uuid",
  "nome": "Dependente Teste API",
  "cpf": "32165498700",
  "dataNascimento": "2015-05-10",
  "parentesco": "filho",
  "usuarioId": "uuid",
  "ativo": true
}
```

### 400 — Dados inválidos

Exemplo de retorno quando `usuarioId` está ausente ou inválido:

```json
{
  "message": [
    "usuarioId must be a UUID"
  ],
  "error": "Bad Request",
  "statusCode": 400
}
```

### 401 — Unauthorized

```json
{
  "message": "Unauthorized",
  "statusCode": 401
}
```
