# Modelagem de Teste de API — Login com Credenciais Válidas

## Teste

**API 01 — Login com credenciais válidas**

## Responsável

Fabricio Lucas

## Endpoint

```http
POST /autenticacao/login
```

## Técnica utilizada

Tabela de decisão.

## Objetivo da modelagem

Validar que a API permite autenticação quando o usuário informa um CPF cadastrado e a senha correta.

## Tabela de decisão

| Regra | Condições | Resultado esperado |
|---|---|---|
| R1 | CPF cadastrado = Sim; Senha correta = Sim | Login realizado com sucesso |
| R2 | CPF cadastrado = Sim; Senha correta = Não | Credenciais inválidas |
| R3 | CPF cadastrado = Não | Credenciais inválidas |

## Caso de teste selecionado

### CT-API-01 — Login com credenciais válidas

Este caso cobre a regra **R1**, em que o usuário informa um CPF existente e uma senha correta.

## Dados de entrada

```json
{
  "cpf": "00000000000",
  "senha": "111111"
}
```

## Resultado esperado

```text
200 OK
```

A resposta deve retornar um `accessToken` e os dados do usuário autenticado.
