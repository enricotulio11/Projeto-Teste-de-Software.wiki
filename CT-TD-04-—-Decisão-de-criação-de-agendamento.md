# CT-TD-04 — Decisão de criação de agendamento

## 1. Identificação

| Campo | Informação |
|---|---|
| ID do caso de teste | CT-TD-04 |
| Técnica utilizada | Tabela de decisão |
| Tipo de teste | Teste de aceite e teste de controle de falha |
| Requisito relacionado | R5 |
| Modo de falha relacionado | F3, F4, F13, F15 |
| Teste relacionado na matriz | T19, TF3, TF4, TF13, TF15 |
| Estado | P |

## 2. Objetivo

Verificar quando o sistema deve permitir a criação de uma consulta.

## 3. Tabela de decisão

| Condição / Regra | R1 | R2 | R3 | R4 | R5 | R6 |
|---|---|---|---|---|---|---|
| Paciente selecionado | S | N | S | S | S | S |
| Local preenchido | S | S | N | S | S | S |
| Especialidade preenchida | S | S | S | N | S | S |
| Horário válido | S | S | S | S | N | S |
| Data válida | S | S | S | S | S | N |
| Resultado esperado | Criar consulta | Bloquear | Bloquear | Bloquear | Bloquear | Bloquear |

## 4. Procedimento

1. Abrir formulário de agendamento.
2. Executar cada regra da tabela.
3. Tentar salvar a consulta.
4. Verificar o comportamento do sistema.

## 5. Resultado esperado

A consulta só deve ser criada quando todos os dados obrigatórios forem válidos.

## 6. Critério de aprovação

O teste será aprovado se todas as combinações inválidas forem bloqueadas.