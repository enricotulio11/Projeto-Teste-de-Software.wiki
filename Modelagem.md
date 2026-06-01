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

[Modelo de caso de teste](Modelo-de-Caso-de-Teste.md)

## 3. Casos de teste por partição de equivalência

| Caso de teste | Técnica | Tipo |
|---|---|---|
| [CT-PE-01 — Login com credenciais válidas e inválidas](CT-PE-01-—-Login-com-credenciais-válidas-e-inválidas.md) | Partição de equivalência | Aceite e controle de falha |
| [CT-PE-02 — Cadastro de dependente com dados válidos e inválidos](CT-PE-02-—-Cadastro-de-dependente-com-dados-válidos-e-inválidos.md) | Partição de equivalência | Aceite e controle de falha |
| [CT-PE-03 — Agendamento com campos obrigatórios preenchidos e ausentes](CT-PE-03-—-Agendamento-com-campos-obrigatórios-preenchidos-e-ausentes.md) | Partição de equivalência | Aceite e controle de falha |
| [CT-PE-04 — Cadastro de responsável com CPF válido e inválido](CT-PE-04-—-Cadastro-de-responsável-com-CPF-válido-e-inválido.md) | Partição de equivalência | Controle de falha |
| [CT-PE-05 — Cadastro com senha válida e inválida](CT-PE-05-—-Cadastro-com-senha-válida-e-inválida.md) | Partição de equivalência | Controle de falha |
| [CT-PE-06 — Cadastro com PIN válido e inválido](CT-PE-06-—-Cadastro-com-PIN-válido-e-inválido.md) | Partição de equivalência | Controle de falha |
| [CT-PE-07 — Agendamento com horário válido e inválido](CT-PE-07-—-Agendamento-com-horário-válido-e-inválido.md) | Partição de equivalência | Controle de falha |
| [CT-PE-08 — Navegação entre telas principais](CT-PE-08-—-Navegação-entre-telas-principais.md) | Partição de equivalência | Aceite e controle de falha |

## 4. Casos de teste por análise de valor de borda

| Caso de teste | Técnica | Tipo |
|---|---|---|
| [CT-VB-01 — Validação de CPF por quantidade de dígitos](CT-VB-01-—-Validação-de-CPF-por-quantidade-de-dígitos.md) | Análise de valor de borda | Controle de falha |
| [CT-VB-02 — Validação do tamanho do PIN](CT-VB-02-—-Validação-do-tamanho-do-PIN.md) | Análise de valor de borda | Controle de falha |
| [CT-VB-03 — Validação do tamanho da senha](CT-VB-03-—-Validação-do-tamanho-da-senha.md) | Análise de valor de borda | Controle de falha |
| [CT-VB-04 — Validação do tamanho do nome do dependente](CT-VB-04-—-Validação-do-tamanho-do-nome-do-dependente.md) | Análise de valor de borda | Aceite e controle de falha |
| [CT-VB-05 — Validação dos limites de horário da consulta](CT-VB-05-—-Validação-dos-limites-de-horário-da-consulta.md) | Análise de valor de borda | Controle de falha |
| [CT-VB-06 — Validação de data passada, atual e futura](CT-VB-06-—-Validação-de-data-passada,-atual-e-futura.md) | Análise de valor de borda | Aceite e controle de falha |
| [CT-VB-07 — Validação do tamanho do campo local da consulta](CT-VB-07-—-Validação-do-tamanho-do-campo-local-da-consulta.md) | Análise de valor de borda | Controle de falha |
| [CT-VB-08 — Validação dos limites da ferramenta de zoom](CT-VB-08-—-Validação-dos-limites-da-ferramenta-de-zoom.md) | Análise de valor de borda | Aceite e controle de falha |

## 5. Casos de teste por tabela de decisão

| Caso de teste | Técnica | Tipo |
|---|---|---|
| [CT-TD-01 — Decisão de autenticação do usuário](CT-TD-01-—-Decisão-de-autenticação-do-usuário.md) | Tabela de decisão | Aceite e controle de falha |
| [CT-TD-02 — Decisão de cadastro do responsável](CT-TD-02-—-Decisão-de-cadastro-do-responsável.md) | Tabela de decisão | Aceite e controle de falha |
| [CT-TD-03 — Decisão de cadastro do dependente](CT-TD-03-—-Decisão-de-cadastro-do-dependente.md) | Tabela de decisão | Aceite e controle de falha |
| [CT-TD-04 — Decisão de criação de agendamento](CT-TD-04-—-Decisão-de-criação-de-agendamento.md) | Tabela de decisão | Aceite e controle de falha |
| [CT-TD-05 — Decisão de exibição no calendário](CT-TD-05-—-Decisão-de-exibição-no-calendário.md) | Tabela de decisão | Aceite e controle de falha |
| [CT-TD-06 — Decisão de edição de consulta](CT-TD-06-—-Decisão-de-edição-de-consulta.md) | Tabela de decisão | Aceite e controle de falha |
| [CT-TD-07 — Decisão de desmarcação de consulta](CT-TD-07-—-Decisão-de-desmarcação-de-consulta.md) | Tabela de decisão | Aceite e controle de falha |
| [CT-TD-08 — Decisão de mensagens de erro](CT-TD-08-—-Decisão-de-mensagens-de-erro.md) | Tabela de decisão | Controle de falha |

## 6. Exemplos mínimos de modelagem

Esta seção destaca um exemplo de modelagem para cada técnica solicitada.

### 6.1 Partição de equivalência

**Caso relacionado:** [CT-PE-01 — Login com credenciais válidas e inválidas](CT-PE-01-—-Login-com-credenciais-válidas-e-inválidas.md)

| Classe | Entrada representativa | Resultado esperado |
|---|---|---|
| Classe válida | CPF válido, senha válida e PIN válido | Acesso permitido |
| Classe inválida | CPF inválido, senha inválida, PIN inválido ou campos vazios | Acesso bloqueado com mensagem de erro |

### 6.2 Análise de valor de borda

**Caso relacionado:** [CT-VB-02 — Validação do tamanho do PIN](CT-VB-02-—-Validação-do-tamanho-do-PIN.md)

| Valor testado | Situação | Resultado esperado |
|---|---|---|
| 3 dígitos | Abaixo do limite | Cadastro bloqueado |
| 4 dígitos | Valor válido | Cadastro permitido |
| 5 dígitos | Acima do limite | Cadastro bloqueado |

### 6.3 Tabela de decisão

**Caso relacionado:** [CT-TD-01 — Decisão de autenticação do usuário](CT-TD-01-—-Decisão-de-autenticação-do-usuário.md)

| CPF válido | Senha válida | PIN válido | Resultado esperado |
|---|---|---|---|
| Sim | Sim | Sim | Acesso permitido |
| Não | Sim | Sim | Acesso bloqueado |
| Sim | Não | Sim | Acesso bloqueado |
| Sim | Sim | Não | Acesso bloqueado |

## 7. Resumo de cobertura

| Técnica | Quantidade mínima exigida | Quantidade entregue |
|---|---:|---:|
| Partição de equivalência | 8 | 8 |
| Análise de valor de borda | 8 | 8 |
| Tabela de decisão | 8 | 8 |
| **Total** | **24** | **24** |

## 8. Conclusão

A modelagem dos casos de teste cobre requisitos funcionais, requisitos de acessibilidade e modos de falha identificados na FMEA.

Os casos de teste documentados nesta seção devem ser utilizados como base para execução, monitoramento e atualização da matriz de rastreabilidade do projeto.
