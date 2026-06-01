# Implementação no Postman — Cadastro de Dependente

## Teste

**API 04 — Gerenciar dependentes: adicionar novo dependente**

## Responsável

Arthur Rodrigues

## Endpoint testado

```http
POST /dependentes
```

## Configuração padrão da requisição

| Item | Valor |
|---|---|
| Método | POST |
| URL | `http://localhost:3000/dependentes` |
| Autenticação | Bearer Token |
| Body | raw / JSON |

## Body da requisição

```json
{
  "nome": "Dependente Teste API",
  "cpf": "32165498700",
  "dataNascimento": "2015-05-10",
  "parentesco": "filho",
  "usuarioId": "18469e1f-49b3-454e-9aaf-ea126cc0ca71"
}
```

## Testes configurados no Postman

```javascript
pm.test("Status code deve ser 201 ou 200", function () {
    pm.expect([200, 201]).to.include(pm.response.code);
});

pm.test("Deve retornar o dependente criado", function () {
    const json = pm.response.json();
    pm.expect(json).to.have.property("id");
    pm.expect(json).to.have.property("nome");
    pm.expect(json).to.have.property("cpf");
    pm.expect(json).to.have.property("usuarioId");
});

pm.test("Nome do dependente deve estar correto", function () {
    const json = pm.response.json();
    pm.expect(json.nome).to.eql("Dependente Teste API");
});

pm.test("CPF do dependente deve estar correto", function () {
    const json = pm.response.json();
    pm.expect(json.cpf).to.eql("32165498700");
});
```

## Passo a passo de execução

1. Realizar login previamente para obter um token válido.
2. Criar uma nova requisição do tipo `POST`.
3. Informar a URL `http://localhost:3000/dependentes`.
4. Configurar a autenticação como **Bearer Token**.
5. Inserir o token válido no campo de autenticação.
6. Configurar o Body como `raw` e formato `JSON`.
7. Inserir os dados do dependente.
8. Inserir os scripts na aba **Scripts / Post-response**.
9. Clicar em **Send**.
10. Conferir se o status retornado foi `201 Created`.
11. Conferir se todos os testes passaram.
