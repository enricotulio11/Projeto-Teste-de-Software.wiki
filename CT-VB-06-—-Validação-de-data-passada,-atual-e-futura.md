# CT-VB-06 — Validação de data passada, atual e futura

## 1. Identificação

| Campo | Informação |
|---|---|
| ID do caso de teste | CT-VB-06 |
| Técnica utilizada | Análise de valor de borda |
| Tipo de teste | Teste de aceite e teste de controle de falha |
| Requisito relacionado | R3, R5 |
| Modo de falha relacionado | F4 |
| Teste relacionado na matriz | T12, T19, TF4 |
| Estado | P |

## 2. Objetivo

Verificar se o sistema bloqueia agendamentos em datas passadas e permite datas atuais ou futuras.

## 3. Pré-condições

- Usuário autenticado.
- Calendário disponível.

## 4. Dados de teste

| Valor | Descrição | Resultado esperado |
|---|---|---|
| Data de ontem | Abaixo da borda válida | Bloqueado |
| Data atual | Borda válida | Aceito |
| Data de amanhã | Acima da borda válida | Aceito |

## 5. Procedimento

1. Abrir o calendário.
2. Selecionar data de ontem, data atual e data de amanhã.
3. Tentar criar consulta em cada uma.
4. Observar o comportamento do sistema.

## 6. Resultado esperado

O sistema deve impedir agendamento em data passada.

## 7. Critério de aprovação

O teste será aprovado se apenas a data passada for bloqueada.