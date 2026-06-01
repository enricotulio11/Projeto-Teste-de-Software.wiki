# Wiki do Projeto MedAgenda

Esta wiki centraliza a documentação de qualidade, requisitos, riscos e casos de teste do projeto **MedAgenda**.

## Navegação recomendada

1. Comece pela visão geral do produto.
2. Consulte requisitos, regras de negócio e histórias de usuário.
3. Veja a modelagem e o plano de qualidade.
4. Acompanhe riscos, rastreabilidade e casos de teste.

## 1. Visão geral

| Página | Conteúdo |
|---|---|
| [[Introdução]] | Contexto inicial do projeto |
| [[Objetivo geral|Objetivo-Geral]] | Objetivo principal do sistema |
| [[Objetivos específicos|Objetivos-Específicos]] | Objetivos detalhados do projeto |

## 2. Requisitos e regras

| Página | Conteúdo |
|---|---|
| [[Requisitos funcionais|Requisitos-Funcionais]] | Funcionalidades previstas para o sistema |
| [[Regras de negócio|Regras-de-Negócio]] | Regras que orientam o comportamento do produto |
| [[Histórias de usuário|Histórias-de-Usuário]] | Necessidades descritas do ponto de vista do usuário |
| [[Modelagem]] | Representações e estrutura do sistema |

## 3. Qualidade, risco e rastreabilidade

| Página | Conteúdo |
|---|---|
| [[Plano de qualidade|Plano-de-Qualidade]] | Estratégia de qualidade do projeto |
| [[Análise e controle de risco do produto|Análise-e-Controle-de-Risco-do-Produto]] | Análise dos riscos do produto |
| [[Controle de risco|Controle-de-Risco]] | Controle e acompanhamento dos riscos |
| [[Monitoramento: rastreabilidade|Monitoramento-Rastreabilidade]] | Matriz de rastreabilidade entre requisitos, falhas e testes |

## 4. Modelo e execução dos testes

| Página | Conteúdo |
|---|---|
| [[Modelo de caso de teste|Modelo-de-Caso-de-Teste]] | Estrutura padrão usada nos casos de teste |
| [[Testes - Arthur Rodrigues|Testes-Arthur-Rodrigues]] | Casos de teste sob responsabilidade do integrante |
| [[Testes - Arthur Silva|Testes-Arthur-Silva]] | Casos de teste sob responsabilidade do integrante |
| [[Testes - Fabricio|Testes-Fabricio]] | Casos de teste sob responsabilidade do integrante |

## 5. Casos de teste

### Partição de equivalência

| ID | Caso de teste |
|---|---|
| CT-PE-01 | [[Login com credenciais válidas e inválidas|CT-PE-01-—-Login-com-credenciais-válidas-e-inválidas]] |
| CT-PE-02 | [[Cadastro de dependente com dados válidos e inválidos|CT-PE-02-—-Cadastro-de-dependente-com-dados-válidos-e-inválidos]] |
| CT-PE-03 | [[Agendamento com campos obrigatórios preenchidos e ausentes|CT-PE-03-—-Agendamento-com-campos-obrigatórios-preenchidos-e-ausentes]] |
| CT-PE-04 | [[Cadastro de responsável com CPF válido e inválido|CT-PE-04-—-Cadastro-de-responsável-com-CPF-válido-e-inválido]] |
| CT-PE-05 | [[Cadastro com senha válida e inválida|CT-PE-05-—-Cadastro-com-senha-válida-e-inválida]] |
| CT-PE-06 | [[Cadastro com PIN válido e inválido|CT-PE-06-—-Cadastro-com-PIN-válido-e-inválido]] |
| CT-PE-07 | [[Agendamento com horário válido e inválido|CT-PE-07-—-Agendamento-com-horário-válido-e-inválido]] |
| CT-PE-08 | [[Navegação entre telas principais|CT-PE-08-—-Navegação-entre-telas-principais]] |

### Tabela de decisão

| ID | Caso de teste |
|---|---|
| CT-TD-01 | [[Decisão de autenticação do usuário|CT-TD-01-—-Decisão-de-autenticação-do-usuário]] |
| CT-TD-02 | [[Decisão de cadastro do responsável|CT-TD-02-—-Decisão-de-cadastro-do-responsável]] |
| CT-TD-03 | [[Decisão de cadastro do dependente|CT-TD-03-—-Decisão-de-cadastro-do-dependente]] |
| CT-TD-04 | [[Decisão de criação de agendamento|CT-TD-04-—-Decisão-de-criação-de-agendamento]] |
| CT-TD-05 | [[Decisão de exibição no calendário|CT-TD-05-—-Decisão-de-exibição-no-calendário]] |
| CT-TD-06 | [[Decisão de edição de consulta|CT-TD-06-—-Decisão-de-edição-de-consulta]] |
| CT-TD-07 | [[Decisão de desmarcação de consulta|CT-TD-07-—-Decisão-de-desmarcação-de-consulta]] |
| CT-TD-08 | [[Decisão de mensagens de erro|CT-TD-08-—-Decisão-de-mensagens-de-erro]] |

### Valor de borda

| ID | Caso de teste |
|---|---|
| CT-VB-01 | [[Validação de CPF por quantidade de dígitos|CT-VB-01-—-Validação-de-CPF-por-quantidade-de-dígitos]] |
| CT-VB-02 | [[Validação do tamanho do PIN|CT-VB-02-—-Validação-do-tamanho-do-PIN]] |
| CT-VB-03 | [[Validação do tamanho da senha|CT-VB-03-—-Validação-do-tamanho-da-senha]] |
| CT-VB-04 | [[Validação do tamanho do nome do dependente|CT-VB-04-—-Validação-do-tamanho-do-nome-do-dependente]] |
| CT-VB-05 | [[Validação dos limites de horário da consulta|CT-VB-05-—-Validação-dos-limites-de-horário-da-consulta]] |
| CT-VB-06 | [[Validação de data passada, atual e futura|CT-VB-06-—-Validação-de-data-passada,-atual-e-futura]] |
| CT-VB-07 | [[Validação do tamanho do campo local da consulta|CT-VB-07-—-Validação-do-tamanho-do-campo-local-da-consulta]] |
| CT-VB-08 | [[Validação dos limites da ferramenta de zoom|CT-VB-08-—-Validação-dos-limites-da-ferramenta-de-zoom]] |
