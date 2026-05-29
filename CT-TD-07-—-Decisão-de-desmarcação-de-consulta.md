# CT-TD-07 — Decisão de desmarcação de consulta

## 1. Identificação

| Campo | Informação |
|---|---|
| ID do caso de teste | CT-TD-07 |
| Técnica utilizada | Tabela de decisão |
| Tipo de teste | Teste de aceite e teste de controle de falha |
| Requisito relacionado | R6 |
| Modo de falha relacionado | F7, F16, F17 |
| Teste relacionado na matriz | T20, TF7 |
| Estado | P |

## 2. Objetivo

Verificar quando a consulta deve ser removida do calendário.

## 3. Tabela de decisão

| Condição / Regra | R1 | R2 | R3 | R4 |
|---|---|---|---|---|
| Data possui consulta | S | N | S | S |
| Usuário selecionou a consulta correta | S | - | N | S |
| Usuário confirmou desmarcação | S | - | S | N |
| Resultado esperado | Remover consulta | Não remover nada | Não remover consulta errada | Manter consulta |

## 4. Procedimento

1. Criar consulta em uma data.
2. Selecionar data com consulta.
3. Executar as regras da tabela.
4. Verificar se a consulta foi removida ou mantida corretamente.

## 5. Resultado esperado

Somente a consulta selecionada deve ser removida após confirmação do usuário.

## 6. Critério de aprovação

O teste será aprovado se nenhuma consulta errada for removida.