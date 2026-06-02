# Modelagem de Teste de API — Cadastro com Senhas Diferentes

## Teste

**API 06 — Cadastro com senhas diferentes**

## Responsável

Arthur Silva

## Endpoint

```http
POST /autenticacao/cadastro
```

## Técnica utilizada

Particionamento de equivalência.

## Objetivo da modelagem

Validar o comportamento da API diante de uma tentativa de cadastro com campo de confirmação de senha diferente da senha informada.

## Partições de equivalência

| Índice | Partição | Descrição | Resultado esperado |
|---|---|---|---|
| P1 | Dados válidos | Cadastro com campos aceitos pelo endpoint | `201 Created` |
| P2 | Campo não permitido | Envio do campo `confirmarSenha`, que não pertence ao contrato da API | `400 Bad Request` |
| P3 | CPF ou e-mail duplicado | CPF ou e-mail já existente | `409 Conflict` |

## Caso de teste selecionado

### CT-API-06 — Cadastro com senha e confirmação de senha diferentes

Este caso cobre a partição **P2**, pois o campo `confirmarSenha` foi enviado, mas não pertence ao contrato da API.

## Dados de entrada

```json
{
  "nome": "Usuario Senha Diferente API",
  "cpf": "98765432112",
  "email": "usuario.senha.diferente12@email.com",
  "senha": "123456",
  "confirmarSenha": "654321"
}
```

## Resultado esperado

```text
400 Bad Request
```

A API deve rejeitar a requisição e impedir o cadastro.
