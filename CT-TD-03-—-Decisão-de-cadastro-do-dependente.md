# CT-TD-03 — Decisão de cadastro do dependente

## 1. Identificação

| Campo | Informação |
|---|---|
| ID do caso de teste | CT-TD-03 |
| Técnica utilizada | Tabela de decisão |
| Tipo de teste | Teste de aceite e teste de controle de falha |
| Requisito relacionado | R1 |
| Modo de falha relacionado | F2, F14 |
| Teste relacionado na matriz | T1, T2, T3, T4, T5, TF2, TF14 |
| Estado | P |

## 2. Objetivo

Verificar quando o cadastro de dependente deve ser permitido.

## 3. Tabela de decisão

| Condição / Regra | R1 | R2 | R3 | R4 |
|---|---|---|---|---|
| Nome válido | S | N | S | S |
| CPF válido | S | S | N | S |
| CPF não duplicado | S | S | S | N |
| Resultado esperado | Permitir cadastro | Bloquear cadastro | Bloquear cadastro | Bloquear cadastro |

## 4. Procedimento

1. Acessar cadastro de dependente.
2. Executar cada combinação da tabela.
3. Tentar salvar o dependente.
4. Verificar se ele aparece na lista de pacientes quando válido.

## 5. Resultado esperado

O dependente só deve ser cadastrado quando nome, CPF e unicidade forem válidos.

## 6. Critério de aprovação

O teste será aprovado se o sistema permitir apenas o cadastro válido.