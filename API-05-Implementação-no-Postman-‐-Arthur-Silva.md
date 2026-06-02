# Implementação no Postman — Cadastro com Campos Válidos

## Teste

**API 05 — Cadastro com todos os campos válidos**

## Responsável

Arthur Silva

## Endpoint testado

```http
POST /autenticacao/cadastro
```

## Configuração padrão da requisição

| Item | Valor |
|---|---|
| Método | POST |
| URL | `http://localhost:3000/autenticacao/cadastro` |
| Autenticação | No Auth |
| Body | raw / JSON |

## Body da requisição

```json
{
  "nome": "Usuario Teste API",
  "cpf": "98765432109",
  "email": "usuario.teste.api09@email.com",
  "senha": "123456"
}
```

## Testes configurados no Postman

```javascript
pm.test("Status code deve ser 201", function () {
    pm.response.to.have.status(201);
});

pm.test("Deve retornar usuário cadastrado", function () {
    const json = pm.response.json();
    pm.expect(json).to.have.property("id");
    pm.expect(json).to.have.property("nome");
    pm.expect(json).to.have.property("cpf");
    pm.expect(json).to.have.property("email");
});

pm.test("Nome do usuário deve estar correto", function () {
    const json = pm.response.json();
    pm.expect(json.nome).to.eql("Usuario Teste API");
});

pm.test("CPF do usuário deve estar correto", function () {
    const json = pm.response.json();
    pm.expect(json.cpf).to.eql("98765432109");
});

pm.test("Email do usuário deve estar correto", function () {
    const json = pm.response.json();
    pm.expect(json.email).to.eql("usuario.teste.api09@email.com");
});

pm.test("Não deve retornar a senha na resposta", function () {
    const json = pm.response.json();
    pm.expect(json).to.not.have.property("senha");
});
```

## Passo a passo de execução

1. Abrir o Postman.
2. Criar uma nova requisição do tipo `POST`.
3. Informar a URL `http://localhost:3000/autenticacao/cadastro`.
4. Configurar o Body como `raw` e formato `JSON`.
5. Inserir os dados válidos de cadastro.
6. Inserir os scripts na aba **Scripts / Post-response**.
7. Clicar em **Send**.
8. Conferir se o status retornado foi `201 Created`.
9. Conferir se todos os testes passaram.
