# Modelagem

## 1. Objetivo

Esta página reúne os links para as páginas filhas que documentam os casos de teste do projeto **MedAgenda**.

Os casos de teste foram modelados com base nas técnicas de teste de caixa preta solicitadas:

- Partição de equivalência;
- Análise de valor de borda;
- Tabela de decisão.

Foram criados 24 casos de teste, atendendo ao critério de pelo menos 2 testes de cada técnica por integrante do grupo.

## 2. Modelo utilizado

O modelo padrão para criação dos casos de teste está disponível na página:

[[modelo de caso de teste]]

## 3. Casos de teste por partição de equivalência

| Caso de teste | Técnica | Tipo |
|---|---|---|
| [[CT-PE-01 — Login com credenciais válidas e inválidas]] | Partição de equivalência | Aceite e controle de falha |
| [[CT-PE-02 — Cadastro de dependente com dados válidos e inválidos]] | Partição de equivalência | Aceite e controle de falha |
| [[CT-PE-03 — Agendamento com campos obrigatórios preenchidos e ausentes]] | Partição de equivalência | Aceite e controle de falha |
| [[CT-PE-04 — Cadastro de responsável com CPF válido e inválido]] | Partição de equivalência | Controle de falha |
| [[CT-PE-05 — Cadastro com senha válida e inválida]] | Partição de equivalência | Controle de falha |
| [[CT-PE-06 — Cadastro com PIN válido e inválido]] | Partição de equivalência | Controle de falha |
| [[CT-PE-07 — Agendamento com horário válido e inválido]] | Partição de equivalência | Controle de falha |
| [[CT-PE-08 — Navegação entre telas principais]] | Partição de equivalência | Aceite e controle de falha |

## 4. Casos de teste por análise de valor de borda

| Caso de teste | Técnica | Tipo |
|---|---|---|
| [[CT-VB-01 — Validação de CPF por quantidade de dígitos]] | Análise de valor de borda | Controle de falha |
| [[CT-VB-02 — Validação do tamanho do PIN]] | Análise de valor de borda | Controle de falha |
| [[CT-VB-03 — Validação do tamanho da senha]] | Análise de valor de borda | Controle de falha |
| [[CT-VB-04 — Validação do tamanho do nome do dependente]] | Análise de valor de borda | Aceite e controle de falha |
| [[CT-VB-05 — Validação dos limites de horário da consulta]] | Análise de valor de borda | Controle de falha |
| [[CT-VB-06 — Validação de data passada, atual e futura]] | Análise de valor de borda | Aceite e controle de falha |
| [[CT-VB-07 — Validação do tamanho do campo local da consulta]] | Análise de valor de borda | Controle de falha |
| [[CT-VB-08 — Validação dos limites da ferramenta de zoom]] | Análise de valor de borda | Aceite e controle de falha |

## 5. Casos de teste por tabela de decisão

| Caso de teste | Técnica | Tipo |
|---|---|---|
| [[CT-TD-01 — Decisão de autenticação do usuário]] | Tabela de decisão | Aceite e controle de falha |
| [[CT-TD-02 — Decisão de cadastro do responsável]] | Tabela de decisão | Aceite e controle de falha |
| [[CT-TD-03 — Decisão de cadastro do dependente]] | Tabela de decisão | Aceite e controle de falha |
| [[CT-TD-04 — Decisão de criação de agendamento]] | Tabela de decisão | Aceite e controle de falha |
| [[CT-TD-05 — Decisão de exibição no calendário]] | Tabela de decisão | Aceite e controle de falha |
| [[CT-TD-06 — Decisão de edição de consulta]] | Tabela de decisão | Aceite e controle de falha |
| [[CT-TD-07 — Decisão de desmarcação de consulta]] | Tabela de decisão | Aceite e controle de falha |
| [[CT-TD-08 — Decisão de mensagens de erro]] | Tabela de decisão | Controle de falha |

## 6. Resumo de cobertura

| Técnica | Quantidade mínima exigida | Quantidade entregue |
|---|---:|---:|
| Partição de equivalência | 8 | 8 |
| Análise de valor de borda | 8 | 8 |
| Tabela de decisão | 8 | 8 |
| **Total** | **24** | **24** |

## 7. Conclusão

A modelagem dos casos de teste cobre requisitos funcionais, requisitos de acessibilidade e modos de falha identificados na FMEA.

Os casos de teste documentados nesta seção devem ser utilizados como base para execução, monitoramento e atualização da matriz de rastreabilidade do projeto.