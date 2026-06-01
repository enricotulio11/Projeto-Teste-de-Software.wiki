# Relatório de Execução de Teste — Cadastro de Dependente

## Teste

**API 04 — Gerenciar dependentes: adicionar novo dependente**

## Responsável

Arthur Rodrigues

## Endpoint testado

```http
POST /dependentes
```

## Ambiente de testes

| Item | Valor |
|---|---|
| Ferramenta | Postman |
| Ambiente | Local |
| Base URL | `http://localhost:3000` |
| Método | POST |
| Endpoint | `/dependentes` |

## Caso de teste e evidência

### CT-API-04 — Cadastro de dependente com dados válidos

**Resultado esperado:** `201 Created`.

**Resultado obtido:** `201 Created`.

**Status:** Aprovado.

**Test Results:** `4/4 Passed`.

## Evidência textual da resposta

```json
{
  "id": "9ff995-83e5-4982-91d3-5724c27795a",
  "nome": "Dependente Teste API",
  "cpf": "32165498700",
  "dataNascimento": "2015-05-10",
  "parentesco": "filho",
  "usuarioId": "18469e1f-49b3-454e-9aaf-ea126cc0ca71",
  "ativo": true,
  "criadoEm": "2026-06-01T19:12:17.000Z",
  "atualizadoEm": "2026-06-01T19:12:17.000Z"
}
```

## Resumo dos resultados

| Total de testes | Aprovados | Reprovados |
|---|---|---|
| 1 | 1 | 0 |

## Conclusão

O endpoint cadastrou corretamente um novo dependente quando a requisição foi enviada com token válido e dados obrigatórios preenchidos.
