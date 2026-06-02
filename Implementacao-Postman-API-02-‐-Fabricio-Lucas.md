# Implementação no Postman — Login com Senha Incorreta

## Teste

**API 02 — Login com senha incorreta**

## Responsável

Fabricio Lucas

## Endpoint testado

```http
POST /autenticacao/login
```

## Configuração padrão da requisição

| Item | Valor |
|---|---|
| Método | POST |
| URL | `http://localhost:3000/autenticacao/login` |
| Autenticação | No Auth |
| Body | raw / JSON |

## Body da requisição

```json
{
  "cpf": "00000000000",
  "senha": "senhaerrada"
}
```

## Testes configurados no Postman

```javascript
pm.test("Status code deve ser 401", function () {
    pm.response.to.have.status(401);
});

pm.test("Deve retornar mensagem de credenciais inválidas", function () {
    const json = pm.response.json();
    pm.expect(json.message).to.include("Credenciais inválidas");
});

pm.test("Não deve retornar accessToken", function () {
    const json = pm.response.json();
    pm.expect(json).to.not.have.property("accessToken");
});
```
