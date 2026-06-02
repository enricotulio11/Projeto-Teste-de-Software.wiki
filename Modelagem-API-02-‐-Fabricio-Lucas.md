# Modelagem de Teste de API — Login com Senha Incorreta

## Teste

**API 02 — Login com senha incorreta**

## Responsável

Fabricio Lucas

## Endpoint

```http
POST /autenticacao/login
```

## Técnica utilizada

Tabela de decisão.

## Objetivo da modelagem

Validar que a API bloqueia a autenticação quando o usuário informa CPF cadastrado, mas senha incorreta.

## Tabela de decisão

| Regra | Condições | Resultado esperado |
|---|---|---|
| R1 | CPF cadastrado = Sim; Senha correta = Sim | Login realizado com sucesso |
| R2 | CPF cadastrado = Sim; Senha correta = Não | Credenciais inválidas |
| R3 | CPF cadastrado = Não | Credenciais inválidas |

## Caso de teste selecionado

### CT-API-02 — Login com senha incorreta

Este caso cobre a regra **R2**, em que o CPF existe no sistema, mas a senha informada está incorreta.

## Dados de entrada

```json
{
  "cpf": "00000000000",
  "senha": "senhaerrada"
}
```

## Resultado esperado

```text
401 Unauthorized
```

A resposta deve informar que as credenciais são inválidas e não deve retornar `accessToken`.
