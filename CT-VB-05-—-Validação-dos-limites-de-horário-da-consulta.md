# CT-VB-05 — Validação dos limites de horário da consulta

## 1. Identificação

| Campo | Informação |
|---|---|
| ID do caso de teste | CT-VB-05 |
| Técnica utilizada | Análise de valor de borda |
| Tipo de teste | Teste de controle de falha |
| Requisito relacionado | R5 |
| Modo de falha relacionado | F15 |
| Teste relacionado na matriz | TF15 |
| Estado | P |

## 2. Objetivo

Verificar se o sistema aceita apenas horários dentro dos limites válidos do formato 24 horas.

## 3. Pré-condições

- Usuário autenticado.
- Formulário de agendamento disponível.

## 4. Dados de teste

| Valor | Descrição | Resultado esperado |
|---|---|---|
| -01:00 | Abaixo do limite | Bloqueado |
| 00:00 | Limite inferior válido | Aceito |
| 23:59 | Limite superior válido | Aceito |
| 24:00 | Acima do limite | Bloqueado |

## 5. Procedimento

1. Abrir formulário de consulta.
2. Preencher paciente, local e especialidade.
3. Informar cada horário da tabela.
4. Tentar salvar a consulta.

## 6. Resultado esperado

O sistema deve aceitar somente horários entre 00:00 e 23:59.

## 7. Critério de aprovação

O teste será aprovado se horários fora do intervalo forem bloqueados.