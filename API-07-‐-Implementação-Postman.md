# Implementação no Postman — Listagem de Usuários por Administrador

## Teste

**API 07 — Admin lista usuários com autenticação válida**

## Responsável

Enrico Tulio

## Etapa anterior — obter token de administrador

Antes da execução do teste, foi realizada autenticação no endpoint:

```http
POST /autenticacao/login
```

Com o body:

```json
{
  "cpf": "00000000000",
  "senha": "111111"
}
```

O token retornado foi salvo em variável de coleção com o script:

```javascript
pm.test("Salvar token do admin", function () {
    const json = pm.response.json();
    pm.collectionVariables.set("adminToken", json.accessToken);
});
```

## Endpoint testado

```http
GET /usuarios
```

## Configuração padrão da requisição

| Item | Valor |
|---|---|
| Método | GET |
| URL | `http://localhost:3000/usuarios` |
| Autenticação | Bearer Token |
| Token | `{{adminToken}}` |
| Body | Não aplicável |

## Body da requisição

Não aplicável.

## Testes configurados no Postman

```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Resposta deve ser uma lista de usuários", function () {
    const json = pm.response.json();
    pm.expect(json).to.be.an("array");
});

pm.test("Lista deve conter pelo menos um usuário", function () {
    const json = pm.response.json();
    pm.expect(json.length).to.be.greaterThan(0);
});

pm.test("Usuários devem possuir campos básicos", function () {
    const json = pm.response.json();
    pm.expect(json[0]).to.have.property("id");
    pm.expect(json[0]).to.have.property("nome");
    pm.expect(json[0]).to.have.property("cpf");
    pm.expect(json[0]).to.have.property("email");
    pm.expect(json[0]).to.have.property("papel");
});

pm.test("Deve existir usuário administrador na lista", function () {
    const json = pm.response.json();
    const admin = json.find(usuario => usuario.cpf === "00000000000" && usuario.papel === "admin");
    pm.expect(admin).to.not.be.undefined;
});
```

## Passo a passo de execução

1. Executar o login do administrador para obter o token.
2. Salvar o token na variável de coleção `adminToken`.
3. Criar uma nova requisição do tipo `GET`.
4. Informar a URL `http://localhost:3000/usuarios`.
5. Configurar a autenticação como **Bearer Token**.
6. Informar o token como `{{adminToken}}`.
7. Manter a requisição sem body.
8. Inserir os scripts na aba **Scripts / Post-response**.
9. Clicar em **Send**.
10. Conferir se o status retornado foi `200 OK`.
11. Conferir se todos os testes passaram.
