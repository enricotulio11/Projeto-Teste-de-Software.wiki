# Monitoramento: Rastreabilidade

## 1. Objetivo

Esta página apresenta a matriz de rastreabilidade do projeto **MedAgenda**, relacionando os testes de aceite aos requisitos do produto e os testes de controle de falha aos modos de falha identificados na análise FMEA.

A matriz permite acompanhar se cada requisito e cada risco identificado possui testes associados, bem como o estado atual de cada teste.

## 2. Legenda dos estados dos testes

| Estado | Significado |
|---|---|
| P | Pendente |
| C | Em construção |
| I | Implementado |
| A | Aprovado |
| R | Reprovado |
| - | Não se aplica |

## 3. Requisitos indexados

| Índice | Requisito original | Descrição resumida |
|---|---|---|
| R1 | RF01 | Gestão de perfis: cadastro de responsável e dependentes |
| R2 | RF02 | Segurança e autenticação com CPF, senha e PIN |
| R3 | RF03 | Calendário e tela principal |
| R4 | RF04 | Ferramenta de zoom |
| R5 | RF05 | Formulário de agendamento de consulta |
| R6 | RF06 | Visualizar, editar e desmarcar consulta marcada |
| R7 | RNF01 | Acessibilidade visual da interface |

## 4. Modos de falha indexados

| Índice | Modo de falha |
|---|---|
| F1 | O sistema permite login com CPF, senha ou PIN inválidos |
| F2 | O sistema aceita dependente com CPF inválido, duplicado ou nome inválido |
| F3 | O sistema permite agendamento sem paciente, local, especialidade ou horário |
| F4 | O sistema permite marcar consulta em data anterior à data atual |
| F5 | Data com consulta marcada não aparece destacada ou exibe informação incorreta |
| F6 | O sistema altera dados incorretos ou perde informações durante a edição da consulta |
| F7 | O sistema não remove a consulta ou remove consulta diferente da selecionada |
| F8 | A ferramenta de zoom não funciona ou prejudica a navegação |
| F9 | O sistema aceita CPF inválido no cadastro do responsável |
| F10 | O sistema permite dois responsáveis com o mesmo CPF |
| F11 | O sistema aceita senha vazia, curta ou incompatível com a confirmação |
| F12 | O sistema permite cadastro sem PIN ou com PIN inválido |
| F13 | O sistema agenda consulta para paciente diferente do selecionado |
| F14 | Dependentes cadastrados não aparecem na lista de seleção do agendamento |
| F15 | O sistema aceita horário vazio, inválido ou fora do formato esperado |
| F16 | Ao clicar em uma data com consulta, o sistema exibe detalhes incompletos ou de outra consulta |
| F17 | Consulta cadastrada desaparece após recarregar a página |
| F18 | Ao criar uma nova consulta, o sistema substitui ou altera uma consulta anterior |
| F19 | O sistema bloqueia uma ação inválida, mas não informa o motivo ao usuário |
| F20 | Botões ou links direcionam para tela incorreta ou não executam ação |

## 5. Testes de aceite

Foram definidos 20 testes de aceite, considerando 5 testes por integrante do grupo.

| Teste | Descrição | Requisito principal |
|---|---|---|
| T1 | Cadastrar dependente com dados válidos | R1 |
| T2 | Impedir cadastro de dependente com campos obrigatórios vazios | R1 |
| T3 | Impedir cadastro de dependente com nome inválido | R1 |
| T4 | Impedir cadastro de dependente com CPF inválido | R1 |
| T5 | Exibir dependente cadastrado na lista de pacientes | R1 |
| T6 | Acessar conta com CPF, senha e PIN corretos | R2 |
| T7 | Bloquear login com CPF inválido | R2 |
| T8 | Bloquear login com senha inválida | R2 |
| T9 | Bloquear login com PIN inválido | R2 |
| T10 | Bloquear login com campos vazios | R2 |
| T11 | Exibir calendário após autenticação | R3 |
| T12 | Abrir formulário ao selecionar data sem consulta | R3 |
| T13 | Exibir informações ao selecionar data com consulta marcada | R3 |
| T14 | Destacar visualmente data com consulta marcada | R3 |
| T15 | Navegar entre datas do calendário | R3 |
| T16 | Abrir interface de zoom ao clicar na lupa | R4 |
| T17 | Aumentar zoom da interface | R4 |
| T18 | Reduzir zoom da interface | R4 |
| T19 | Marcar consulta com paciente, local, especialidade e horário válidos | R5 |
| T20 | Desmarcar consulta previamente cadastrada | R6 |

## 6. Testes de controle de falha

Foram definidos 20 testes de controle de falha, considerando 5 testes por integrante do grupo.

| Teste | Descrição | Modo de falha principal |
|---|---|---|
| TF1 | Testar login com credenciais inválidas | F1 |
| TF2 | Testar cadastro inválido ou duplicado de dependente | F2 |
| TF3 | Testar agendamento com campos obrigatórios ausentes | F3 |
| TF4 | Testar bloqueio de agendamento em data passada | F4 |
| TF5 | Testar exibição correta da consulta no calendário | F5 |
| TF6 | Testar edição de consulta sem perda ou troca de dados | F6 |
| TF7 | Testar desmarcação da consulta selecionada | F7 |
| TF8 | Testar funcionamento da ferramenta de zoom | F8 |
| TF9 | Testar validação de CPF do responsável | F9 |
| TF10 | Testar bloqueio de CPF duplicado no cadastro | F10 |
| TF11 | Testar validação de senha e confirmação de senha | F11 |
| TF12 | Testar obrigatoriedade e formato do PIN | F12 |
| TF13 | Testar vínculo correto entre consulta e paciente selecionado | F13 |
| TF14 | Testar exibição dos dependentes no formulário de agendamento | F14 |
| TF15 | Testar validação do horário da consulta | F15 |
| TF16 | Testar exibição correta dos detalhes da consulta selecionada | F16 |
| TF17 | Testar persistência da consulta após recarregar a página | F17 |
| TF18 | Testar múltiplas consultas em datas diferentes sem sobrescrita | F18 |
| TF19 | Testar mensagens de erro em ações inválidas | F19 |
| TF20 | Testar navegação entre telas e botões principais | F20 |

## 7. Matriz de rastreabilidade — requisitos e modos de falha

### 7.1 Testes de aceite

| Teste | R1 | R2 | R3 | R4 | R5 | R6 | R7 | F1 | F2 | F3 | F4 | F5 | F6 | F7 | F8 | F9 | F10 | F11 | F12 | F13 | F14 | F15 | F16 | F17 | F18 | F19 | F20 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| T1 | P | - | - | - | - | - | - | - | P | - | - | - | - | - | - | - | - | - | - | - | P | - | - | - | - | - | - |
| T2 | P | - | - | - | - | - | - | - | P | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | P | - |
| T3 | P | - | - | - | - | - | - | - | P | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | P | - |
| T4 | P | - | - | - | - | - | - | - | P | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | P | - |
| T5 | P | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | P | - | - | - | - | - | - |
| T6 | - | P | - | - | - | - | - | P | - | - | - | - | - | - | - | - | - | - | P | - | - | - | - | - | - | - | P |
| T7 | - | P | - | - | - | - | - | P | - | - | - | - | - | - | - | P | - | - | - | - | - | - | - | - | - | P | - |
| T8 | - | P | - | - | - | - | - | P | - | - | - | - | - | - | - | - | - | P | - | - | - | - | - | - | - | P | - |
| T9 | - | P | - | - | - | - | - | P | - | - | - | - | - | - | - | - | - | - | P | - | - | - | - | - | - | P | - |
| T10 | - | P | - | - | - | - | - | P | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | P | - |
| T11 | - | - | P | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | P |
| T12 | - | - | P | - | P | - | - | - | - | P | P | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | P |
| T13 | - | - | P | - | - | P | - | - | - | - | - | P | - | - | - | - | - | - | - | - | - | - | P | - | - | - | - |
| T14 | - | - | P | - | - | P | - | - | - | - | - | P | - | - | - | - | - | - | - | - | - | - | P | - | - | - | - |
| T15 | - | - | P | - | - | - | - | - | - | - | - | P | - | - | - | - | - | - | - | - | - | - | - | - | - | - | P |
| T16 | - | - | - | P | - | - | P | - | - | - | - | - | - | - | P | - | - | - | - | - | - | - | - | - | - | - | P |
| T17 | - | - | - | P | - | - | P | - | - | - | - | - | - | - | P | - | - | - | - | - | - | - | - | - | - | - | - |
| T18 | - | - | - | P | - | - | P | - | - | - | - | - | - | - | P | - | - | - | - | - | - | - | - | - | - | - | - |
| T19 | - | - | - | - | P | - | - | - | - | P | P | - | - | - | - | - | - | - | - | P | - | P | - | P | P | P | - |
| T20 | - | - | - | - | - | P | - | - | - | - | - | P | - | P | - | - | - | - | - | - | - | - | P | P | - | - | P |

### 7.2 Testes de controle de falha

| Teste | R1 | R2 | R3 | R4 | R5 | R6 | R7 | F1 | F2 | F3 | F4 | F5 | F6 | F7 | F8 | F9 | F10 | F11 | F12 | F13 | F14 | F15 | F16 | F17 | F18 | F19 | F20 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| TF1 | - | P | - | - | - | - | - | P | - | - | - | - | - | - | - | - | - | - | P | - | - | - | - | - | - | P | - |
| TF2 | P | - | - | - | - | - | - | - | P | - | - | - | - | - | - | P | - | - | - | - | P | - | - | - | - | P | - |
| TF3 | - | - | - | - | P | - | - | - | - | P | - | - | - | - | - | - | - | - | - | P | - | P | - | - | - | P | - |
| TF4 | - | - | P | - | P | - | - | - | - | - | P | - | - | - | - | - | - | - | - | - | - | - | - | - | - | P | - |
| TF5 | - | - | P | - | - | P | - | - | - | - | - | P | - | - | - | - | - | - | - | - | - | - | P | P | - | - | - |
| TF6 | - | - | - | - | P | P | - | - | - | - | - | - | P | - | - | - | - | - | - | - | - | - | P | P | P | P | - |
| TF7 | - | - | - | - | - | P | - | - | - | - | - | P | - | P | - | - | - | - | - | - | - | - | P | P | - | - | - |
| TF8 | - | - | - | P | - | - | P | - | - | - | - | - | - | - | P | - | - | - | - | - | - | - | - | - | - | - | P |
| TF9 | P | P | - | - | - | - | - | - | - | - | - | - | - | - | - | P | - | - | - | - | - | - | - | - | - | P | - |
| TF10 | P | P | - | - | - | - | - | - | - | - | - | - | - | - | - | - | P | - | - | - | - | - | - | - | - | P | - |
| TF11 | - | P | - | - | - | - | - | P | - | - | - | - | - | - | - | - | - | P | - | - | - | - | - | - | - | P | - |
| TF12 | - | P | - | - | - | - | - | P | - | - | - | - | - | - | - | - | - | - | P | - | - | - | - | - | - | P | - |
| TF13 | P | - | - | - | P | P | - | - | - | - | - | - | - | - | - | - | - | - | - | P | - | - | P | - | - | - | - |
| TF14 | P | - | - | - | P | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | P | - | - | - | - | - | - |
| TF15 | - | - | - | - | P | - | - | - | - | P | - | - | - | - | - | - | - | - | - | - | - | P | - | - | - | P | - |
| TF16 | - | - | P | - | - | P | - | - | - | - | - | P | - | - | - | - | - | - | - | - | - | - | P | P | - | - | - |
| TF17 | - | - | P | - | P | P | - | - | - | - | - | P | - | - | - | - | - | - | - | - | - | - | P | P | - | - | - |
| TF18 | - | - | P | - | P | P | - | - | - | - | - | P | - | - | - | - | - | - | - | - | - | - | P | P | P | - | - |
| TF19 | P | P | - | - | P | - | - | P | P | P | P | - | - | - | - | P | P | P | P | - | - | P | - | - | - | P | - |
| TF20 | P | P | P | P | P | P | P | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | P |

## 8. Resumo de cobertura

| Tipo | Quantidade exigida | Quantidade entregue |
|---|---:|---:|
| Testes de aceite | 5 por integrante x 4 integrantes = 20 | 20 |
| Testes de controle de falha | 5 por integrante x 4 integrantes = 20 | 20 |
| Requisitos rastreados | Todos os requisitos indexados | 7 |
| Modos de falha rastreados | Todos os modos de falha da FMEA | 20 |

## 9. Conclusão

A matriz de rastreabilidade relaciona os testes de aceite aos requisitos do MedAgenda e os testes de controle aos modos de falha identificados na FMEA.

Com isso, é possível monitorar quais requisitos e riscos já possuem testes associados, além de acompanhar o estado de cada teste ao longo do desenvolvimento e validação do produto.
