# CT-PE-08 — Navegação entre telas principais

## 1. Identificação

| Campo | Informação |
|---|---|
| ID do caso de teste | CT-PE-08 |
| Técnica utilizada | Partição de equivalência |
| Tipo de teste | Teste de aceite e teste de controle de falha |
| Requisito relacionado | R1, R2, R3, R4, R5, R6, R7 |
| Modo de falha relacionado | F20 |
| Teste relacionado na matriz | T11, T12, T16, T20, TF20 |
| Estado | P |

## 2. Objetivo

Verificar se os botões e links principais direcionam para as telas corretas.

## 3. Pré-condições

- Sistema disponível.
- Usuário autenticado quando necessário.

## 4. Dados de teste

| Classe | Ação | Resultado esperado |
|---|---|---|
| Válida | Clicar em login | Acessar tela principal |
| Válida | Clicar em cadastro | Acessar tela de cadastro |
| Válida | Clicar em adicionar consulta | Abrir formulário de consulta |
| Válida | Clicar em editar consulta | Abrir edição da consulta |
| Inválida | Botão sem ação ou destino incorreto | Deve ser corrigido |

## 5. Procedimento

1. Acessar o sistema.
2. Clicar em cada botão principal.
3. Verificar a tela ou ação resultante.
4. Registrar comportamentos incorretos.

## 6. Resultado esperado

Todos os botões devem executar a ação correta.

## 7. Critério de aprovação

O teste será aprovado se todos os fluxos principais funcionarem corretamente.