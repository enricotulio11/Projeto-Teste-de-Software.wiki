# CT-TD-08 — Decisão de mensagens de erro

## 1. Identificação

| Campo | Informação |
|---|---|
| ID do caso de teste | CT-TD-08 |
| Técnica utilizada | Tabela de decisão |
| Tipo de teste | Teste de controle de falha |
| Requisito relacionado | R1, R2, R5 |
| Modo de falha relacionado | F19 |
| Teste relacionado na matriz | TF19 |
| Estado | P |

## 2. Objetivo

Verificar se o sistema apresenta mensagens adequadas para ações inválidas.

## 3. Tabela de decisão

| Condição / Regra | R1 | R2 | R3 | R4 |
|---|---|---|---|---|
| Campo obrigatório vazio | S | N | N | N |
| CPF inválido | N | S | N | N |
| Login inválido | N | N | S | N |
| Horário inválido | N | N | N | S |
| Resultado esperado | Mensagem de campo obrigatório | Mensagem de CPF inválido | Mensagem de login inválido | Mensagem de horário inválido |

## 4. Procedimento

1. Executar uma ação inválida.
2. Observar a mensagem apresentada.
3. Comparar a mensagem com a regra correspondente.
4. Registrar caso o sistema não informe o motivo do erro.

## 5. Resultado esperado

O sistema deve apresentar mensagem clara e compatível com o erro ocorrido.

## 6. Critério de aprovação

O teste será aprovado se cada erro apresentar uma mensagem compreensível e específica.