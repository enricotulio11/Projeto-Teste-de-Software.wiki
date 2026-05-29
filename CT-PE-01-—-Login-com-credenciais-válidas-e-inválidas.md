# CT-PE-01 — Login com credenciais válidas e inválidas

## 1. Identificação

| Campo | Informação |
|---|---|
| ID do caso de teste | CT-PE-01 |
| Técnica utilizada | Partição de equivalência |
| Tipo de teste | Teste de aceite e teste de controle de falha |
| Requisito relacionado | R2 |
| Modo de falha relacionado | F1 |
| Teste relacionado na matriz | T6, T7, T8, T9, T10, TF1 |
| Estado | P |

## 2. Objetivo

Verificar se o sistema permite login apenas quando CPF, senha e PIN forem válidos.

## 3. Pré-condições

- Usuário previamente cadastrado.
- Tela de login disponível.

## 4. Dados de teste

| Classe | CPF | Senha | PIN | Resultado esperado |
|---|---|---|---|---|
| Válida | CPF cadastrado | Senha correta | PIN correto | Login permitido |
| Inválida | CPF inválido | Senha correta | PIN correto | Login bloqueado |
| Inválida | CPF cadastrado | Senha incorreta | PIN correto | Login bloqueado |
| Inválida | CPF cadastrado | Senha correta | PIN incorreto | Login bloqueado |
| Inválida | Campo vazio | Campo vazio | Campo vazio | Login bloqueado |

## 5. Procedimento

1. Acessar a tela de login.
2. Informar os dados de cada classe de equivalência.
3. Clicar no botão de entrar.
4. Observar o comportamento do sistema.

## 6. Resultado esperado

O sistema deve permitir acesso somente quando CPF, senha e PIN forem válidos.

## 7. Critério de aprovação

O teste será aprovado se o sistema bloquear todas as classes inválidas e permitir apenas a classe válida.