# Implementação no Postman — Acesso ao Dashboard sem Autenticação

## Teste

**API 03 — Acessar dashboard sem autenticação**

## Responsável

Arthur Rodrigues

## Endpoint testado

```http
GET /painel/resumo
```

## Configuração padrão da requisição

| Item | Valor |
|---|---|
| Método | GET |
| URL | `http://localhost:3000/painel/resumo` |
| Autenticação | No Auth |
| Body | Não aplicável |

## Body da requisição

Não aplicável.

## Testes configurados no Postman

```javascript
pm.test("Status code deve ser 401", function () {
    pm.response.to.have.status(401);
});

pm.test("Deve indicar acesso não autorizado", function () {
    const json = pm.response.json();
    pm.expect(json).to.have.property("statusCode");
    pm.expect(json.statusCode).to.eql(401);
});

pm.test("Não deve retornar dados do painel", function () {
    const json = pm.response.json();
    pm.expect(json).to.not.have.property("totalUsuarios");
    pm.expect(json).to.not.have.property("totalAgendamentos");
});
```

## Passo a passo de execução

1. Abrir o Postman.
2. Criar uma nova requisição do tipo `GET`.
3. Informar a URL `http://localhost:3000/painel/resumo`.
4. Configurar a autenticação como **No Auth**.
5. Manter a requisição sem body.
6. Inserir os scripts na aba **Scripts / Post-response**.
7. Clicar em **Send**.
8. Conferir se o status retornado foi `401 Unauthorized`.
9. Conferir se todos os testes passaram.
