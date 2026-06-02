# Modelagem de Teste de API — Cadastro com Campos Válidos

## Teste

**API 05 — Cadastro com todos os campos válidos**

## Responsável

Arthur Silva

## Endpoint

```http
POST /autenticacao/cadastro
```

## Técnica utilizada

Particionamento de equivalência.

## Objetivo da modelagem

Validar que a API permite o cadastro de usuário quando todos os campos obrigatórios estão válidos.

## Partições de equivalência

| Índice | Partição | Descrição | Resultado esperado |
|---|---|---|---|
| P1 | Dados válidos | Nome, CPF, e-mail e senha válidos | `201 Created` |
| P2 | CPF ou e-mail duplicado | CPF ou e-mail já cadastrado | `409 Conflict` |
| P3 | Campos inválidos | Campos obrigatórios ausentes ou inválidos | `400 Bad Request` |

## Caso de teste selecionado

### CT-API-05 — Cadastro com todos os campos válidos

Este caso cobre a partição **P1**, em que os dados enviados estão válidos e ainda não estão cadastrados no sistema.

## Dados de entrada

```json
{
  "nome": "Usuario Teste API",
  "cpf": "98765432109",
  "email": "usuario.teste.api09@email.com",
  "senha": "123456"
}
```

## Resultado esperado

```text
201 Created
```

A resposta deve retornar os dados do usuário cadastrado e não deve retornar a senha.
