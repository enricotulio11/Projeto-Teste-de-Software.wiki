# CT-PE-02 — Cadastro de dependente com dados válidos e inválidos

## 1. Identificação

| Campo | Informação |
|---|---|
| ID do caso de teste | CT-PE-02 |
| Técnica utilizada | Partição de equivalência |
| Tipo de teste | Teste de aceite e teste de controle de falha |
| Requisito relacionado | R1 |
| Modo de falha relacionado | F2 |
| Teste relacionado na matriz | T1, T2, T3, T4, T5, TF2 |
| Estado | P |

## 2. Objetivo

Verificar se o sistema aceita apenas dependentes com dados válidos.

## 3. Pré-condições

- Responsável autenticado no sistema.
- Tela de cadastro de dependente disponível.

## 4. Dados de teste

| Classe | Nome | CPF | Resultado esperado |
|---|---|---|---|
| Válida | Nome apenas com letras | CPF válido e não cadastrado | Cadastro permitido |
| Inválida | Nome vazio | CPF válido | Cadastro bloqueado |
| Inválida | Nome com números | CPF válido | Cadastro bloqueado |
| Inválida | Nome válido | CPF inválido | Cadastro bloqueado |
| Inválida | Nome válido | CPF duplicado | Cadastro bloqueado |

## 5. Procedimento

1. Acessar o cadastro de dependente.
2. Inserir os dados conforme as classes definidas.
3. Acionar o botão de salvar.
4. Verificar se o dependente foi ou não cadastrado.

## 6. Resultado esperado

O sistema deve cadastrar apenas dependentes com nome válido, CPF válido e CPF não duplicado.

## 7. Critério de aprovação

O teste será aprovado se apenas a classe válida for aceita.