# Análise e Controle de Risco de Produto

## 1. Objetivo

Esta página apresenta a análise FMEA do produto **MedAgenda**, considerando apenas possíveis modos de falha relacionados ao comportamento do produto de software. Foram desconsiderados aspectos de processo, gestão, equipe, infraestrutura ou operação.

A análise foi construída a partir dos comportamentos especificados nos requisitos funcionais e regras de negócio do projeto, com foco na identificação de falhas que possam afetar o uso correto, seguro e acessível do sistema.

## 2. Critérios utilizados na FMEA

Para a priorização dos riscos foi utilizada a metodologia FMEA, considerando os seguintes critérios:

- **Severidade (S):** impacto da falha para o usuário e para o funcionamento do produto.
- **Ocorrência (O):** probabilidade estimada de a falha ocorrer.
- **Detecção (D):** dificuldade de detectar a falha antes que ela afete o usuário.
- **RPN:** número de prioridade de risco, calculado por `S × O × D`.

### Escala adotada

| Valor | Severidade | Ocorrência | Detecção |
|---|---|---|---|
| 1 a 3 | Baixa | Baixa probabilidade | Fácil detecção |
| 4 a 6 | Média | Probabilidade moderada | Detecção moderada |
| 7 a 10 | Alta | Alta probabilidade | Difícil detecção |

## 3. Tabela FMEA

| ID | Função / comportamento especificado | Modo de falha do produto | Efeito da falha para o usuário | Possível causa no produto | S | O | D | RPN | Ação recomendada |
|---|---|---|---|---|---:|---:|---:|---:|---|
| MF01 | Autenticar usuário com CPF, senha e PIN | O sistema permite login com CPF, senha ou PIN inválidos | Usuário não autorizado pode acessar dados sensíveis de saúde e calendário familiar | Validação incorreta das credenciais ou falha na regra de autenticação | 10 | 3 | 4 | 120 | Testar login com credenciais válidas, inválidas, campos vazios e combinações parciais |
| MF02 | Cadastrar dependente vinculado ao responsável | O sistema aceita dependente com CPF inválido, duplicado ou nome inválido | Dados inconsistentes na gestão familiar e risco de agendamento para pessoa incorreta | Falha na validação de CPF, obrigatoriedade de campos ou unicidade | 8 | 5 | 5 | 200 | Testar cadastro de dependente com dados válidos, inválidos, CPF duplicado e campos obrigatórios vazios |
| MF03 | Criar agendamento de consulta | O sistema permite agendamento sem paciente, local, especialidade ou horário | Consulta registrada de forma incompleta, impedindo o uso correto do calendário | Falha na validação dos campos mínimos do formulário | 9 | 5 | 4 | 180 | Testar tentativa de agendamento com cada campo obrigatório ausente |
| MF04 | Bloquear agendamento em data passada | O sistema permite marcar consulta em data anterior à data atual | Usuário pode criar registros sem validade prática, prejudicando o planejamento | Falha na validação da data selecionada no calendário ou no formulário | 7 | 4 | 5 | 140 | Testar seleção e envio de agendamento em data passada, data atual e data futura |
| MF05 | Exibir consultas no calendário | Data com consulta marcada não aparece destacada ou exibe informação incorreta | Usuário pode esquecer consulta ou interpretar que não há compromisso marcado | Falha na atualização visual do calendário ou associação incorreta entre data e consulta | 8 | 5 | 6 | 240 | Testar criação de consulta e verificar se a data fica destacada e se os dados exibidos correspondem ao agendamento |
| MF06 | Editar consulta marcada | O sistema altera dados incorretos ou perde informações já cadastradas durante a edição | Usuário pode ficar com consulta registrada em horário, local, paciente ou especialidade errada | Falha no preenchimento prévio dos dados ou no salvamento da edição | 8 | 4 | 6 | 192 | Testar edição de paciente, local, especialidade e horário, validando persistência correta |
| MF07 | Desmarcar consulta marcada | O sistema não remove a consulta ou remove consulta diferente da selecionada | Usuário pode manter compromisso cancelado ou apagar informação de outra consulta | Falha na identificação da consulta selecionada ou na atualização do calendário | 9 | 3 | 6 | 162 | Testar exclusão de consulta e verificar remoção dos dados e retorno visual da data ao estado padrão |
| MF08 | Aplicar ferramenta de zoom / acessibilidade visual | O zoom não funciona, não altera a interface ou prejudica a navegação | Usuário idoso ou com dificuldade visual pode não conseguir usar o sistema adequadamente | Falha no componente de zoom ou incompatibilidade visual na interface | 7 | 4 | 5 | 140 | Testar abertura da ferramenta de zoom, aplicação de aumento/redução e legibilidade da tela |

## 4. Priorização dos riscos

A ordenação por RPN indica os riscos que devem receber maior atenção nos testes de controle.

| Prioridade | ID | Modo de falha resumido | RPN |
|---:|---|---|---:|
| 1 | MF05 | Consulta marcada não aparece corretamente no calendário | 240 |
| 2 | MF02 | Cadastro inválido de dependente | 200 |
| 3 | MF06 | Edição incorreta de consulta | 192 |
| 4 | MF03 | Agendamento incompleto | 180 |
| 5 | MF07 | Desmarcação incorreta de consulta | 162 |
| 6 | MF04 | Agendamento em data passada | 140 |
| 7 | MF08 | Falha na ferramenta de zoom | 140 |
| 8 | MF01 | Login indevido com credenciais inválidas | 120 |

## 5. Matriz FMEA — Severidade × Ocorrência

A matriz abaixo representa graficamente os modos de falha de acordo com os valores de **Severidade** e **Ocorrência**. Quanto mais próximo do canto superior direito, maior a criticidade do risco.

| Severidade \ Ocorrência | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---:|---|---|---|---|---|---|---|---|---|---|
| 10 |  |  | MF01 |  |  |  |  |  |  |  |
| 9 |  |  | MF07 |  | MF03 |  |  |  |  |  |
| 8 |  |  |  | MF06 | MF02 / MF05 |  |  |  |  |  |
| 7 |  |  |  | MF04 / MF08 |  |  |  |  |  |  |
| 6 |  |  |  |  |  |  |  |  |  |  |
| 5 |  |  |  |  |  |  |  |  |  |  |
| 4 |  |  |  |  |  |  |  |  |  |  |
| 3 |  |  |  |  |  |  |  |  |  |  |
| 2 |  |  |  |  |  |  |  |  |  |  |
| 1 |  |  |  |  |  |  |  |  |  |  |

## 6. Classificação visual dos riscos

| Faixa de RPN | Classificação | Interpretação |
|---:|---|---|
| 1 a 99 | Baixo | Monitorar e testar em fluxo normal |
| 100 a 199 | Médio | Criar testes específicos de controle |
| 200 ou mais | Alto | Priorizar testes e correções antes da entrega |

## 7. Conclusão da análise

A FMEA indica que os principais riscos do produto MedAgenda estão relacionados à confiabilidade do calendário, cadastro de dependentes, edição de consultas e validação dos dados mínimos de agendamento.

Esses pontos são críticos porque o objetivo do produto é auxiliar o usuário no controle de consultas médicas de responsáveis e dependentes. Portanto, falhas que comprometam a exibição, criação, edição ou remoção de consultas podem afetar diretamente a utilidade do sistema.

As ações de controle propostas devem ser executadas por meio de testes funcionais, testes de validação de campos, testes de interface e testes de fluxo completo do usuário.