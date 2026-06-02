# Relatório de Execução de Teste — Cadastro com Campos Válidos

## Teste

**API 05 — Cadastro com todos os campos válidos**

## Responsável

Arthur Silva

## Endpoint testado

```http
POST /autenticacao/cadastro
```

## Ambiente de testes

| Item | Valor |
|---|---|
| Ferramenta | Postman |
| Ambiente | Local |
| Base URL | `http://localhost:3000` |
| Método | POST |
| Endpoint | `/autenticacao/cadastro` |

## Caso de teste e evidência

### CT-API-05 — Cadastro com todos os campos válidos

**Resultado esperado:** `201 Created`.

**Resultado obtido:** `201 Created`.

**Status:** Aprovado.

**Test Results:** `6/6 Passed`.

## Evidência textual da resposta

```json
{
  "id": "bb62bf8-ac67-48db-a897-323791b696c8",
  "nome": "Usuario Teste API",
  "cpf": "98765432109",
  "email": "usuario.teste.api09@email.com",
  "papel": "paciente",
  "ativo": true,
  "bloqueado": false,
  "tentativasLogin": 0,
  "criadoEm": "2026-06-01T19:39:56.000Z",
  "atualizadoEm": "2026-06-01T19:39:56.000Z"
}
```

## Resumo dos resultados

| Total de testes | Aprovados | Reprovados |
|---|---|---|
| 1 | 1 | 0 |

## Conclusão

O endpoint cadastrou corretamente um novo usuário com dados válidos e não retornou a senha na resposta, atendendo ao comportamento esperado.
