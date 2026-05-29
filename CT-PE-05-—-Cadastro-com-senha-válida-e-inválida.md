# CT-PE-05 — Cadastro com senha válida e inválida

## 1. Identificação

| Campo | Informação |
|---|---|
| ID do caso de teste | CT-PE-05 |
| Técnica utilizada | Partição de equivalência |
| Tipo de teste | Teste de controle de falha |
| Requisito relacionado | R2 |
| Modo de falha relacionado | F11 |
| Teste relacionado na matriz | TF11 |
| Estado | P |

## 2. Objetivo

Verificar se o sistema aceita apenas senhas válidas e confirmação correspondente.

## 3. Pré-condições

- Tela de cadastro disponível.

## 4. Dados de teste

| Classe | Senha | Confirmação | Resultado esperado |
|---|---|---|---|
| Válida | Senha dentro do padrão | Igual à senha | Cadastro permitido |
| Inválida | Senha vazia | Vazia | Cadastro bloqueado |
| Inválida | Senha curta | Igual à senha | Cadastro bloqueado |
| Inválida | Senha válida | Diferente da senha | Cadastro bloqueado |

## 5. Procedimento

1. Acessar a tela de cadastro.
2. Preencher os dados do usuário.
3. Variar senha e confirmação conforme as classes.
4. Tentar concluir o cadastro.

## 6. Resultado esperado

O sistema deve permitir cadastro somente com senha válida e confirmação igual.

## 7. Critério de aprovação

O teste será aprovado se as classes inválidas forem bloqueadas.