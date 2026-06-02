# Modelagem de Teste de Interface — Logout Redireciona para Login

## Teste

**T-UI-08 — Logout redireciona para tela de login**

## Responsável

Enrico Tulio

## Interface testada

```text
/login
/dashboard
```

## Técnica utilizada

Particionamento de equivalência.

## Objetivo da modelagem

Validar que um usuário autenticado, ao clicar no botão **Sair**, tem sua sessão encerrada e é redirecionado para a tela de login.

## Partições de equivalência

| Índice | Partição | Descrição | Resultado esperado |
|---|---|---|---|
| P1 | Usuário autenticado realiza logout | Usuário acessa o dashboard e clica em Sair | Redirecionamento para `/login` |
| P2 | Usuário não autenticado tenta acessar área protegida | Usuário sem sessão tenta acessar dashboard | Redirecionamento para `/login` |
| P3 | Usuário autenticado permanece no sistema | Usuário não clica em Sair | Permanece na área autenticada |

## Caso de teste selecionado

### CT-UI-08 — Logout redireciona para login

Este caso cobre a partição **P1**, em que um usuário autenticado acessa o dashboard e executa a ação de logout.

## Massa de dados utilizada

| Campo | Valor |
|---|---|
| CPF | `12345678901` |
| Senha | `123456` |
| Página esperada após login | `/dashboard` |
| Página esperada após logout | `/login` |

## Fluxo modelado

1. Acessar a tela de login.
2. Informar CPF de usuário comum.
3. Informar senha válida.
4. Enviar o formulário de login.
5. Aguardar redirecionamento para `/dashboard`.
6. Clicar no botão **Sair**.
7. Validar se a URL atual mudou para `/login`.

## Resultado esperado

```text
Após clicar no botão Sair, o sistema deve redirecionar o usuário para /login.
```

## Critério de aprovação

O teste será considerado aprovado se, após o clique no botão **Sair**, a URL atual for `http://localhost:5173/login`.