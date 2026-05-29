# CT-PE-06 — Cadastro com PIN válido e inválido

## 1. Identificação

| Campo | Informação |
|---|---|
| ID do caso de teste | CT-PE-06 |
| Técnica utilizada | Partição de equivalência |
| Tipo de teste | Teste de controle de falha |
| Requisito relacionado | R2 |
| Modo de falha relacionado | F12 |
| Teste relacionado na matriz | TF12 |
| Estado | P |

## 2. Objetivo

Verificar se o sistema exige PIN válido no cadastro e autenticação.

## 3. Pré-condições

- Tela de cadastro ou login disponível.

## 4. Dados de teste

| Classe | PIN | Resultado esperado |
|---|---|---|
| Válida | PIN numérico no tamanho esperado | Ação permitida |
| Inválida | PIN vazio | Ação bloqueada |
| Inválida | PIN com letras | Ação bloqueada |
| Inválida | PIN menor que o esperado | Ação bloqueada |
| Inválida | PIN maior que o esperado | Ação bloqueada |

## 5. Procedimento

1. Acessar a tela que solicita PIN.
2. Informar os valores de cada classe.
3. Tentar concluir a ação.
4. Observar o comportamento do sistema.

## 6. Resultado esperado

O sistema deve aceitar apenas PIN numérico válido.

## 7. Critério de aprovação

O teste será aprovado se apenas a classe válida for aceita.