# CT-TD-05 — Decisão de exibição no calendário

## 1. Identificação

| Campo | Informação |
|---|---|
| ID do caso de teste | CT-TD-05 |
| Técnica utilizada | Tabela de decisão |
| Tipo de teste | Teste de aceite e teste de controle de falha |
| Requisito relacionado | R3, R6 |
| Modo de falha relacionado | F5, F16, F17 |
| Teste relacionado na matriz | T13, T14, TF5, TF16, TF17 |
| Estado | P |

## 2. Objetivo

Verificar a decisão do sistema ao selecionar datas com ou sem consulta.

## 3. Tabela de decisão

| Condição / Regra | R1 | R2 | R3 | R4 |
|---|---|---|---|---|
| Data possui consulta | S | N | S | S |
| Consulta possui dados completos | S | - | N | S |
| Dados persistem após recarregar | S | - | S | N |
| Resultado esperado | Exibir detalhes corretos | Abrir novo agendamento | Exibir alerta ou impedir exibição incorreta | Manter ou recuperar dados corretamente |

## 4. Procedimento

1. Criar uma consulta válida.
2. Selecionar data com consulta.
3. Selecionar data sem consulta.
4. Recarregar a página e verificar permanência dos dados.

## 5. Resultado esperado

Datas com consulta devem exibir detalhes corretos; datas sem consulta devem permitir novo agendamento.

## 6. Critério de aprovação

O teste será aprovado se a exibição do calendário corresponder ao estado real das consultas.