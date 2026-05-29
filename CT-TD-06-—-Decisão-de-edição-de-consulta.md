# CT-TD-06 — Decisão de edição de consulta

## 1. Identificação

| Campo | Informação |
|---|---|
| ID do caso de teste | CT-TD-06 |
| Técnica utilizada | Tabela de decisão |
| Tipo de teste | Teste de aceite e teste de controle de falha |
| Requisito relacionado | R6 |
| Modo de falha relacionado | F6, F16, F18 |
| Teste relacionado na matriz | TF6 |
| Estado | P |

## 2. Objetivo

Verificar quando uma edição de consulta deve ser salva ou bloqueada.

## 3. Tabela de decisão

| Condição / Regra | R1 | R2 | R3 | R4 |
|---|---|---|---|---|
| Consulta selecionada existe | S | N | S | S |
| Novos dados são válidos | S | S | N | S |
| Usuário confirma alteração | S | S | S | N |
| Resultado esperado | Salvar edição | Bloquear edição | Bloquear edição | Manter dados anteriores |

## 4. Procedimento

1. Criar uma consulta.
2. Abrir a edição.
3. Executar cada regra da tabela.
4. Verificar os dados após salvar ou cancelar.

## 5. Resultado esperado

A edição só deve ser salva quando a consulta existir, os dados forem válidos e o usuário confirmar.

## 6. Critério de aprovação

O teste será aprovado se o sistema não perder nem trocar dados durante a edição.