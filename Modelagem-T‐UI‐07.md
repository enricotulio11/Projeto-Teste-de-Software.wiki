# Modelagem de Teste de Interface — Painel Admin: Listar Usuários

## Teste

**T-UI-07 — Admin visualiza lista de usuários**

## Responsável

Enrico Tulio

## Interface testada

```text
/login
/admin
/admin/usuarios
```

## Técnica utilizada

Tabela de decisão.

## Objetivo da modelagem

Validar que um usuário autenticado com perfil de administrador consegue acessar a funcionalidade de gerenciamento de usuários e visualizar a tela de gestão de usuários.

## Tabela de decisão

| Regra | Usuário logado | Papel do usuário | Ação realizada | Resultado esperado |
|---|---|---|---|---|
| R1 | Sim | Admin | Acessar painel admin e clicar em Gerenciar Usuários | A tela Gestão de Usuários deve ser exibida |
| R2 | Não | — | Tentar acessar área administrativa | Usuário deve ser redirecionado para login |
| R3 | Sim | Usuário comum | Tentar acessar área administrativa | Acesso deve ser negado ou redirecionado |

## Caso de teste selecionado

### CT-UI-07 — Admin visualiza lista de usuários

Este caso cobre a regra **R1**, em que o usuário está autenticado como administrador e acessa a área de gerenciamento de usuários.

## Massa de dados utilizada

| Campo | Valor |
|---|---|
| CPF | `00000000000` |
| Senha | `111111` |
| Perfil esperado | Admin |

## Fluxo modelado

1. Acessar a tela de login.
2. Informar CPF de administrador.
3. Informar senha válida.
4. Enviar o formulário de login.
5. Aguardar redirecionamento para `/admin`.
6. Verificar se o card/opção **Gerenciar Usuários** está visível.
7. Clicar em **Gerenciar Usuários**.
8. Validar se a tela contém o texto **Gestão de Usuários**.

## Resultado esperado

```text
A página de Gestão de Usuários deve ser carregada com sucesso.
```

## Critério de aprovação

O teste será considerado aprovado se, após o login como administrador e o clique na opção **Gerenciar Usuários**, o sistema exibir a tela contendo o texto **Gestão de Usuários**.