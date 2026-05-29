# CT-PE-07 — Agendamento com horário válido e inválido

## 1. Identificação

| Campo | Informação |
|---|---|
| ID do caso de teste | CT-PE-07 |
| Técnica utilizada | Partição de equivalência |
| Tipo de teste | Teste de controle de falha |
| Requisito relacionado | R5 |
| Modo de falha relacionado | F15 |
| Teste relacionado na matriz | TF15 |
| Estado | P |

## 2. Objetivo

Verificar se o sistema aceita apenas horários válidos para consulta.

## 3. Pré-condições

- Usuário autenticado.
- Formulário de agendamento disponível.

## 4. Dados de teste

| Classe | Horário | Resultado esperado |
|---|---|---|
| Válida | 08:30 | Consulta cadastrada |
| Válida | 14:00 | Consulta cadastrada |
| Inválida | Campo vazio | Cadastro bloqueado |
| Inválida | 25:00 | Cadastro bloqueado |
| Inválida | Texto no campo de horário | Cadastro bloqueado |

## 5. Procedimento

1. Abrir o formulário de agendamento.
2. Preencher paciente, local e especialidade.
3. Variar o campo horário conforme as classes.
4. Tentar salvar a consulta.

## 6. Resultado esperado

O sistema deve aceitar somente horários em formato válido.

## 7. Critério de aprovação

O teste será aprovado se horários inválidos forem rejeitados.