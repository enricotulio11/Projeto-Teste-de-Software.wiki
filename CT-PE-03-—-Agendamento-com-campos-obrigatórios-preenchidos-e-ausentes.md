# CT-PE-03 — Agendamento com campos obrigatórios preenchidos e ausentes

## 1. Identificação

| Campo | Informação |
|---|---|
| ID do caso de teste | CT-PE-03 |
| Técnica utilizada | Partição de equivalência |
| Tipo de teste | Teste de aceite e teste de controle de falha |
| Requisito relacionado | R5 |
| Modo de falha relacionado | F3 |
| Teste relacionado na matriz | T19, TF3 |
| Estado | P |

## 2. Objetivo

Verificar se o sistema impede o agendamento quando campos obrigatórios estiverem ausentes.

## 3. Pré-condições

- Usuário autenticado.
- Ao menos um paciente disponível.
- Formulário de agendamento disponível.

## 4. Dados de teste

| Classe | Paciente | Local | Especialidade | Horário | Resultado esperado |
|---|---|---|---|---|---|
| Válida | Preenchido | Preenchido | Preenchida | Preenchido | Agendamento permitido |
| Inválida | Vazio | Preenchido | Preenchida | Preenchido | Agendamento bloqueado |
| Inválida | Preenchido | Vazio | Preenchida | Preenchido | Agendamento bloqueado |
| Inválida | Preenchido | Preenchido | Vazia | Preenchido | Agendamento bloqueado |
| Inválida | Preenchido | Preenchido | Preenchida | Vazio | Agendamento bloqueado |

## 5. Procedimento

1. Abrir o formulário de agendamento.
2. Inserir os dados conforme cada classe.
3. Clicar em salvar consulta.
4. Verificar o resultado.

## 6. Resultado esperado

O sistema deve salvar somente agendamentos com todos os campos obrigatórios preenchidos.

## 7. Critério de aprovação

O teste será aprovado se o sistema bloquear todas as classes inválidas.