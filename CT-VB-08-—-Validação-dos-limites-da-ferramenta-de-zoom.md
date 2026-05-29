# CT-VB-08 — Validação dos limites da ferramenta de zoom

## 1. Identificação

| Campo | Informação |
|---|---|
| ID do caso de teste | CT-VB-08 |
| Técnica utilizada | Análise de valor de borda |
| Tipo de teste | Teste de aceite e teste de controle de falha |
| Requisito relacionado | R4, R7 |
| Modo de falha relacionado | F8 |
| Teste relacionado na matriz | T16, T17, T18, TF8 |
| Estado | P |

## 2. Objetivo

Verificar se a ferramenta de zoom respeita limites de aumento e redução sem prejudicar a interface.

## 3. Pré-condições

- Usuário na tela principal.
- Ferramenta de zoom disponível.

## 4. Dados de teste

| Valor | Descrição | Resultado esperado |
|---|---|---|
| Redução mínima | Limite inferior do zoom | Interface continua utilizável |
| Zoom padrão | Valor intermediário | Interface normal |
| Aumento máximo | Limite superior do zoom | Interface continua utilizável |
| Acima do máximo | Tentativa além do limite | Sistema impede ou mantém limite |

## 5. Procedimento

1. Clicar no ícone de lupa.
2. Reduzir o zoom até o limite.
3. Aumentar o zoom até o limite.
4. Verificar legibilidade e navegação.

## 6. Resultado esperado

A ferramenta deve alterar o zoom sem quebrar a interface.

## 7. Critério de aprovação

O teste será aprovado se a interface continuar navegável nos limites testados.