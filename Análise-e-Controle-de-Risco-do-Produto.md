# Análise e Controle de Risco de Produto

## 1. Objetivo

Esta página apresenta a análise FMEA do produto **MedAgenda**, considerando apenas possíveis modos de falha relacionados ao comportamento do produto de software.

Foram desconsiderados aspectos de processo, gestão, equipe, infraestrutura ou operação, conforme solicitado no enunciado da atividade.

A análise foi construída a partir dos comportamentos especificados para o sistema, considerando funcionalidades como autenticação, cadastro de responsáveis e dependentes, calendário, criação, edição e desmarcação de consultas, além de aspectos de acessibilidade e usabilidade do produto.

## 2. Critérios utilizados na FMEA

Para a priorização dos riscos foi utilizada a metodologia FMEA, considerando os seguintes critérios:

- **Severidade (S):** impacto da falha para o usuário e para o funcionamento do produto.
- **Ocorrência (O):** probabilidade estimada de a falha ocorrer.
- **Detecção (D):** dificuldade de detectar a falha antes que ela afete o usuário.
- **RPN:** número de prioridade de risco, calculado por `S × O × D`.

## 3. Escala adotada

| Valor | Severidade | Ocorrência | Detecção |
|---|---|---|---|
| 1 a 3 | Baixa | Baixa probabilidade | Fácil detecção |
| 4 a 6 | Média | Probabilidade moderada | Detecção moderada |
| 7 a 10 | Alta | Alta probabilidade | Difícil detecção |

## 4. Tabela FMEA

| ID | Função / comportamento especificado | Modo de falha do produto | Efeito da falha para o usuário | Possível causa no produto | S | O | D | RPN | Ação recomendada |
|---|---|---|---|---|---:|---:|---:|---:|---|
| MF01 | Autenticar usuário com CPF, senha e PIN | O sistema permite login com CPF, senha ou PIN inválidos | Usuário não autorizado pode acessar dados sensíveis e calendário familiar | Validação incorreta das credenciais ou falha na regra de autenticação | 10 | 3 | 4 | 120 | Testar login com credenciais válidas, inválidas, campos vazios e combinações parciais |
| MF02 | Cadastrar dependente vinculado ao responsável | O sistema aceita dependente com CPF inválido, duplicado ou nome inválido | Dados inconsistentes na gestão familiar e risco de agendamento para pessoa incorreta | Falha na validação de CPF, obrigatoriedade de campos ou unicidade | 8 | 5 | 5 | 200 | Testar cadastro de dependente com dados válidos, inválidos, CPF duplicado e campos obrigatórios vazios |
| MF03 | Criar agendamento de consulta | O sistema permite agendamento sem paciente, local, especialidade ou horário | Consulta registrada de forma incompleta, impedindo o uso correto do calendário | Falha na validação dos campos mínimos do formulário | 9 | 5 | 4 | 180 | Testar tentativa de agendamento com cada campo obrigatório ausente |
| MF04 | Bloquear agendamento em data passada | O sistema permite marcar consulta em data anterior à data atual | Usuário pode criar registros sem validade prática, prejudicando o planejamento | Falha na validação da data selecionada no calendário ou no formulário | 7 | 4 | 5 | 140 | Testar seleção e envio de agendamento em data passada, data atual e data futura |
| MF05 | Exibir consultas no calendário | Data com consulta marcada não aparece destacada ou exibe informação incorreta | Usuário pode esquecer consulta ou interpretar que não há compromisso marcado | Falha na atualização visual do calendário ou associação incorreta entre data e consulta | 8 | 5 | 6 | 240 | Testar criação de consulta e verificar se a data fica destacada e se os dados exibidos correspondem ao agendamento |
| MF06 | Editar consulta marcada | O sistema altera dados incorretos ou perde informações já cadastradas durante a edição | Usuário pode ficar com consulta registrada em horário, local, paciente ou especialidade errada | Falha no preenchimento prévio dos dados ou no salvamento da edição | 8 | 4 | 6 | 192 | Testar edição de paciente, local, especialidade e horário, validando persistência correta |
| MF07 | Desmarcar consulta marcada | O sistema não remove a consulta ou remove consulta diferente da selecionada | Usuário pode manter compromisso cancelado ou apagar informação de outra consulta | Falha na identificação da consulta selecionada ou na atualização do calendário | 9 | 3 | 6 | 162 | Testar exclusão de consulta e verificar remoção dos dados e retorno visual da data ao estado padrão |
| MF08 | Aplicar ferramenta de zoom / acessibilidade visual | O zoom não funciona, não altera a interface ou prejudica a navegação | Usuário idoso ou com dificuldade visual pode não conseguir usar o sistema adequadamente | Falha no componente de zoom ou incompatibilidade visual na interface | 7 | 4 | 5 | 140 | Testar abertura da ferramenta de zoom, aplicação de aumento/redução e legibilidade da tela |
| MF09 | Validar CPF no cadastro do responsável | O sistema aceita CPF em formato inválido no cadastro do responsável | Usuário pode criar uma conta com identificação incorreta, comprometendo autenticação e vínculo dos dados | Falha na máscara, validação de formato ou cálculo do dígito verificador | 8 | 5 | 5 | 200 | Testar cadastro com CPF válido, CPF incompleto, CPF com letras, CPF com números repetidos e CPF inválido |
| MF10 | Garantir CPF único por usuário | O sistema permite dois responsáveis com o mesmo CPF | Pode haver duplicidade de conta e conflito no acesso aos dados do usuário | Falha na regra de unicidade do CPF | 9 | 4 | 5 | 180 | Testar criação de conta com CPF já cadastrado |
| MF11 | Validar senha no cadastro | O sistema aceita senha vazia, muito curta ou incompatível com a confirmação | Usuário pode criar conta insegura ou não conseguir acessar posteriormente | Falha na validação de senha e confirmação de senha | 7 | 5 | 4 | 140 | Testar senha vazia, senha curta, senha diferente da confirmação e senha válida |
| MF12 | Validar PIN obrigatório | O sistema permite cadastro sem PIN ou com PIN inválido | A camada adicional de segurança fica comprometida | Falha na obrigatoriedade ou validação do campo PIN | 8 | 4 | 5 | 160 | Testar cadastro com PIN válido, PIN vazio, PIN com letras e PIN fora do tamanho esperado |
| MF13 | Selecionar perfil de paciente para consulta | O sistema agenda consulta para paciente diferente do selecionado | Consulta pode ser atribuída ao responsável ou dependente errado | Falha no controle de estado ou associação entre paciente e consulta | 9 | 4 | 6 | 216 | Testar agendamento alternando entre responsável e dependentes |
| MF14 | Exibir lista de pacientes cadastrados | Dependentes cadastrados não aparecem na lista de seleção do agendamento | Usuário não consegue marcar consulta para o dependente correto | Falha no carregamento ou atualização da lista de pacientes | 8 | 4 | 6 | 192 | Testar cadastro de dependente e verificar se ele aparece no formulário de consulta |
| MF15 | Validar horário da consulta | O sistema aceita horário vazio, inválido ou fora do formato esperado | Consulta pode ser salva sem horário confiável | Falha na validação do campo de horário | 8 | 5 | 4 | 160 | Testar horários válidos, campo vazio e formatos inválidos |
| MF16 | Exibir detalhes da consulta selecionada | Ao clicar em uma data com consulta, o sistema exibe detalhes incompletos ou de outra consulta | Usuário pode comparecer ao local, horário ou especialidade errada | Falha na busca ou associação dos dados da consulta | 9 | 4 | 6 | 216 | Testar abertura de consulta marcada e conferência de todos os dados exibidos |
| MF17 | Manter consultas após atualização da página | Consulta cadastrada desaparece após recarregar a página | Usuário perde o registro do compromisso e pode faltar à consulta | Falha na persistência dos dados ou armazenamento local | 9 | 4 | 7 | 252 | Testar criação de consulta, recarregamento da página e permanência dos dados |
| MF18 | Evitar sobrescrita de consultas em datas diferentes | Ao criar uma nova consulta, o sistema substitui ou altera uma consulta anterior indevidamente | Usuário perde informações de consultas já cadastradas | Falha no armazenamento de múltiplos registros ou chaveamento por data | 9 | 4 | 7 | 252 | Testar criação de múltiplas consultas em datas diferentes e verificar se todas permanecem corretas |
| MF19 | Exibir mensagens de erro claras | O sistema bloqueia uma ação inválida, mas não informa o motivo ao usuário | Usuário não entende como corrigir o erro e pode abandonar o uso do sistema | Falha no feedback visual ou textual das validações | 6 | 6 | 5 | 180 | Testar ações inválidas e verificar se o sistema apresenta mensagens compreensíveis |
| MF20 | Navegação entre telas principais | Botões ou links direcionam para tela incorreta ou não executam ação | Usuário não consegue acessar cadastro, login, calendário ou formulário corretamente | Falha de roteamento, evento de clique ou ligação entre componentes | 7 | 5 | 5 | 175 | Testar todos os botões e fluxos principais de navegação |

## 5. Priorização dos riscos

A ordenação por RPN indica os riscos que devem receber maior atenção nos testes de controle.

| Prioridade | ID | Modo de falha resumido | RPN |
|---:|---|---|---:|
| 1 | MF17 | Consulta desaparece após atualizar a página | 252 |
| 2 | MF18 | Nova consulta sobrescreve consulta anterior | 252 |
| 3 | MF05 | Consulta marcada não aparece corretamente no calendário | 240 |
| 4 | MF13 | Consulta é atribuída ao paciente errado | 216 |
| 5 | MF16 | Detalhes incorretos da consulta selecionada | 216 |
| 6 | MF02 | Cadastro inválido de dependente | 200 |
| 7 | MF09 | CPF inválido aceito no cadastro do responsável | 200 |
| 8 | MF06 | Edição incorreta de consulta | 192 |
| 9 | MF14 | Dependente não aparece no agendamento | 192 |
| 10 | MF03 | Agendamento incompleto | 180 |
| 11 | MF10 | CPF duplicado no cadastro de responsável | 180 |
| 12 | MF19 | Falta de mensagem clara para erro | 180 |
| 13 | MF20 | Navegação incorreta entre telas | 175 |
| 14 | MF07 | Desmarcação incorreta de consulta | 162 |
| 15 | MF12 | Cadastro sem PIN válido | 160 |
| 16 | MF15 | Horário inválido aceito na consulta | 160 |
| 17 | MF04 | Agendamento em data passada | 140 |
| 18 | MF08 | Falha na ferramenta de zoom | 140 |
| 19 | MF11 | Senha inválida aceita no cadastro | 140 |
| 20 | MF01 | Login indevido com credenciais inválidas | 120 |

## 6. Matriz FMEA — Severidade × Ocorrência

A matriz abaixo representa graficamente os modos de falha de acordo com os valores de **Severidade** e **Ocorrência**. Quanto mais próximo do canto superior direito, maior a criticidade do risco.

| Severidade \ Ocorrência | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---:|---|---|---|---|---|---|---|---|---|---|
| 10 |  |  | MF01 |  |  |  |  |  |  |  |
| 9 |  |  | MF07 | MF10 / MF13 / MF16 / MF17 / MF18 | MF03 |  |  |  |  |  |
| 8 |  |  |  | MF06 / MF12 / MF14 | MF02 / MF05 / MF09 / MF15 |  |  |  |  |  |
| 7 |  |  |  | MF04 / MF08 | MF11 / MF20 |  |  |  |  |  |
| 6 |  |  |  |  |  | MF19 |  |  |  |  |
| 5 |  |  |  |  |  |  |  |  |  |  |
| 4 |  |  |  |  |  |  |  |  |  |  |
| 3 |  |  |  |  |  |  |  |  |  |  |
| 2 |  |  |  |  |  |  |  |  |  |  |
| 1 |  |  |  |  |  |  |  |  |  |  |

## 7. Classificação visual dos riscos

| Faixa de RPN | Classificação | Interpretação |
|---:|---|---|
| 1 a 99 | Baixo | Monitorar e testar em fluxo normal |
| 100 a 199 | Médio | Criar testes específicos de controle |
| 200 ou mais | Alto | Priorizar testes e correções antes da entrega |

## 8. Conclusão da análise

A FMEA indica que os principais riscos do produto MedAgenda estão relacionados à persistência dos dados de consulta, confiabilidade do calendário, vínculo correto entre paciente e agendamento, cadastro de usuários e dependentes, edição e desmarcação de consultas.

Esses pontos são críticos porque o objetivo do produto é auxiliar o usuário no controle de consultas médicas próprias e de seus dependentes. Portanto, falhas que comprometam a criação, visualização, edição, exclusão ou permanência dos agendamentos podem afetar diretamente a utilidade do sistema.

As ações de controle propostas devem ser executadas por meio de testes funcionais, testes de validação de campos, testes de interface, testes de persistência e testes de fluxo completo do usuário.