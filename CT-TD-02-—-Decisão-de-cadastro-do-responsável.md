# CT-TD-01 — Decisão de autenticação do usuário

## 1. Identificação

| Campo | Informação |
|---|---|
| ID do caso de teste | CT-TD-01 |
| Técnica utilizada | Tabela de decisão |
| Tipo de teste | Teste de aceite e teste de controle de falha |
| Requisito relacionado | R2 |
| Modo de falha relacionado | F1 |
| Teste relacionado na matriz | T6, T7, T8, T9, T10, TF1 |
| Estado | P |

## 2. Objetivo

Verificar a decisão do sistema diante das combinações de CPF, senha e PIN.

## 3. Tabela de decisão

| Condição / Regra | R1 | R2 | R3 | R4 |
|---|---|---|---|---|
| CPF válido | S | N | S | S |
| Senha válida | S | S | N | S |
| PIN válido | S | S | S | N |
| Resultado esperado | Permitir login | Bloquear login | Bloquear login | Bloquear login |

## 4. Procedimento

1. Acessar login.
2. Executar cada regra da tabela.
3. Clicar em entrar.
4. Comparar o resultado obtido com o esperado.

## 5. Resultado esperado

Somente a regra em que CPF, senha e PIN são válidos deve permitir login.

## 6. Critério de aprovação

O teste será aprovado se todas as decisões forem respeitadas.