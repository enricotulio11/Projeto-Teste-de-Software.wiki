# Implementação no Postman — Login com Credenciais Válidas

## Teste

**API 01 — Login com credenciais válidas**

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
  "senha": "111111"
}
```

## Testes configurados no Postman

```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Deve retornar accessToken", function () {
    const json = pm.response.json();
    pm.expect(json).to.have.property("accessToken");
    pm.expect(json.accessToken).to.be.a("string");
});

pm.test("Deve retornar dados do usuário autenticado", function () {
    const json = pm.response.json();
    pm.expect(json).to.have.property("usuario");
    pm.expect(json.usuario).to.have.property("id");
    pm.expect(json.usuario).to.have.property("cpf");
    pm.expect(json.usuario).to.have.property("papel");
});

pm.test("Usuário autenticado deve ser administrador", function () {
    const json = pm.response.json();
    pm.expect(json.usuario.cpf).to.eql("00000000000");
    pm.expect(json.usuario.papel).to.eql("admin");
});
```