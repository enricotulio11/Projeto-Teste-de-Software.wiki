# Implementação no Postman — Cadastro com Senhas Diferentes

## Teste

**API 06 — Cadastro com senhas diferentes**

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
  "nome": "Usuario Senha Diferente API",
  "cpf": "98765432112",
  "email": "usuario.senha.diferente12@email.com",
  "senha": "123456",
  "confirmarSenha": "654321"
}
```

## Testes configurados no Postman

```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Deve retornar erro relacionado à senha", function () {
    const json = pm.response.json();
    const mensagem = Array.isArray(json.message) ? json.message.join(" ") : json.message;
    pm.expect(mensagem.toLowerCase()).to.include("senha");
});
```

## Passo a passo de execução

1. Abrir o Postman.
2. Criar uma nova requisição do tipo `POST`.
3. Informar a URL `http://localhost:3000/autenticacao/cadastro`.
4. Configurar o Body como `raw` e formato `JSON`.
5. Inserir os dados com `senha` e `confirmarSenha` diferentes.
6. Inserir os scripts na aba **Scripts / Post-response**.
7. Clicar em **Send**.
8. Conferir se o status retornado foi `400 Bad Request`.
9. Conferir se todos os testes passaram.
