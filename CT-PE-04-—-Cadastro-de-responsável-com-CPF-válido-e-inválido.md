# CT-PE-04 — Cadastro de responsável com CPF válido e inválido

## 1. Identificação

| Campo | Informação |
|---|---|
| ID do caso de teste | CT-PE-04 |
| Técnica utilizada | Partição de equivalência |
| Tipo de teste | Teste de controle de falha |
| Requisito relacionado | R1, R2 |
| Modo de falha relacionado | F9 |
| Teste relacionado na matriz | TF9 |
| Estado | P |

## 2. Objetivo

Verificar se o sistema aceita apenas CPF válido no cadastro do responsável.

## 3. Pré-condições

- Tela de cadastro de responsável disponível.

## 4. Dados de teste

| Classe | CPF | Resultado esperado |
|---|---|---|
| Válida | CPF com formato e dígitos verificadores válidos | Cadastro permitido |
| Inválida | CPF incompleto | Cadastro bloqueado |
| Inválida | CPF com letras | Cadastro bloqueado |
| Inválida | CPF com todos os dígitos iguais | Cadastro bloqueado |
| Inválida | CPF com dígito verificador incorreto | Cadastro bloqueado |

## 5. Procedimento

1. Acessar a tela de cadastro.
2. Informar cada tipo de CPF.
3. Preencher os demais campos corretamente.
4. Tentar concluir o cadastro.

## 6. Resultado esperado

O sistema deve aceitar apenas CPF válido.

## 7. Critério de aprovação

O teste será aprovado se todos os CPFs inválidos forem rejeitados.