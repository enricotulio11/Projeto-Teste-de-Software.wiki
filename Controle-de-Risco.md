# Controle de Risco

## 1. Objetivo

Esta página apresenta as ações de controle baseadas em teste para os modos de falha identificados na análise FMEA do produto MedAgenda.

Cada ação de controle está associada a um modo de falha e descreve, de forma sucinta, o teste necessário para reduzir ou detectar o risco antes da entrega do produto.

## 2. Ações de controle baseadas em teste

| ID da ação | Modo de falha controlado | Descrição sucinta do teste | Resultado esperado |
|---|---|---|---|
| AC01 | MF01 — O sistema permite login com CPF, senha ou PIN inválidos | Executar testes de login informando credenciais corretas, CPF inválido, senha inválida, PIN inválido, campos vazios e combinações parcialmente corretas | O sistema deve permitir acesso apenas quando CPF, senha e PIN forem válidos. Nos demais casos, deve bloquear o acesso e apresentar mensagem de erro |
| AC02 | MF02 — O sistema aceita dependente com CPF inválido, duplicado ou nome inválido | Tentar cadastrar dependente com dados válidos, CPF inválido, CPF duplicado, nome com números ou símbolos e campos obrigatórios vazios | O sistema deve salvar apenas dependentes com nome válido, CPF válido e CPF não duplicado |
| AC03 | MF03 — O sistema permite agendamento sem paciente, local, especialidade ou horário | Tentar marcar consulta deixando, individualmente, cada campo obrigatório vazio: paciente, local, especialidade e horário | O sistema deve impedir o cadastro incompleto e informar ao usuário quais campos precisam ser preenchidos |
| AC04 | MF04 — O sistema permite marcar consulta em data anterior à data atual | Selecionar uma data passada no calendário e tentar confirmar o agendamento. Repetir o teste com data atual e data futura | O sistema deve bloquear datas passadas e permitir apenas datas válidas conforme a regra do produto |
| AC05 | MF05 — Data com consulta marcada não aparece destacada ou exibe informação incorreta | Criar uma consulta com paciente, local, especialidade e horário. Depois, retornar ao calendário e verificar se a data está destacada e se os dados apresentados correspondem ao cadastro | A data com consulta deve aparecer visualmente destacada e, ao ser selecionada, deve exibir as informações corretas da consulta |
| AC06 | MF06 — O sistema altera dados incorretos ou perde informações durante a edição da consulta | Criar uma consulta, abrir a edição, alterar paciente, local, especialidade e horário separadamente, salvar e consultar novamente os dados | O sistema deve manter os dados não alterados e atualizar corretamente apenas os campos editados |
| AC07 | MF07 — O sistema não remove a consulta ou remove consulta diferente da selecionada | Criar uma consulta, selecionar a data marcada, clicar em “Desmarcar Consulta” e verificar se a consulta foi removida. Repetir o teste quando houver consultas em datas diferentes | Apenas a consulta selecionada deve ser removida, e a data deve voltar ao estado visual padrão |
| AC08 | MF08 — A ferramenta de zoom não funciona ou prejudica a navegação | Acionar o ícone de lupa, aplicar aumento e redução de zoom e verificar se os elementos continuam legíveis e utilizáveis | A ferramenta deve abrir corretamente, aplicar zoom positivo e negativo e manter a interface navegável |
| AC09 | MF09 — O sistema aceita CPF inválido no cadastro do responsável | Tentar cadastrar responsável com CPF válido, CPF incompleto, CPF com letras, CPF com números repetidos e CPF com dígito verificador inválido | O sistema deve aceitar apenas CPF válido |
| AC10 | MF10 — O sistema permite dois responsáveis com o mesmo CPF | Criar um usuário com CPF válido e tentar cadastrar outro usuário com o mesmo CPF | O sistema deve impedir o cadastro duplicado e informar que o CPF já está em uso |
| AC11 | MF11 — O sistema aceita senha vazia, curta ou incompatível com a confirmação | Tentar cadastrar usuário com senha vazia, senha curta, senha diferente da confirmação e senha válida | O sistema deve aceitar apenas senha válida e confirmação correspondente |
| AC12 | MF12 — O sistema permite cadastro sem PIN ou com PIN inválido | Tentar cadastrar usuário com PIN válido, PIN vazio, PIN com letras e PIN fora do tamanho esperado | O sistema deve aceitar apenas PIN válido e obrigatório |
| AC13 | MF13 — O sistema agenda consulta para paciente diferente do selecionado | Cadastrar responsável e dependente, selecionar cada perfil separadamente e criar consultas para cada um | Cada consulta deve ficar vinculada ao paciente selecionado no momento do agendamento |
| AC14 | MF14 — Dependentes cadastrados não aparecem na lista de seleção do agendamento | Cadastrar um dependente e abrir o formulário de agendamento | O dependente recém-cadastrado deve aparecer como opção de paciente |
| AC15 | MF15 — O sistema aceita horário vazio, inválido ou fora do formato esperado | Tentar cadastrar consulta com horário válido, horário vazio, horário incompleto e horário em formato inválido | O sistema deve aceitar apenas horários válidos |
| AC16 | MF16 — Ao clicar em uma data com consulta, o sistema exibe detalhes incompletos ou de outra consulta | Criar consultas em datas diferentes e abrir cada data individualmente para conferir os detalhes exibidos | Cada data deve exibir somente os dados da consulta correspondente |
| AC17 | MF17 — Consulta cadastrada desaparece após recarregar a página | Criar uma consulta válida, atualizar a página e verificar se a consulta permanece no calendário | A consulta deve permanecer salva e visível após recarregamento |
| AC18 | MF18 — Ao criar uma nova consulta, o sistema substitui ou altera uma consulta anterior | Criar consultas em datas diferentes e verificar se uma nova consulta não remove nem altera as anteriores | Todas as consultas devem permanecer salvas corretamente em suas respectivas datas |
| AC19 | MF19 — O sistema bloqueia uma ação inválida, mas não informa o motivo ao usuário | Executar ações inválidas, como cadastro incompleto, CPF inválido e agendamento sem horário | O sistema deve exibir mensagens claras indicando o problema e orientando a correção |
| AC20 | MF20 — Botões ou links direcionam para tela incorreta ou não executam ação | Testar os botões e links principais, como login, cadastro, voltar, abrir calendário, adicionar consulta, editar e desmarcar | Todos os botões devem direcionar para a tela correta ou executar a ação esperada |

## 3. Detalhamento dos testes de controle

### AC01 — Teste de autenticação com CPF, senha e PIN

**Modo de falha controlado:** MF01

**Descrição do teste:** Validar que o sistema só permite acesso quando os três fatores informados pelo usuário estão corretos: CPF, senha e PIN.

| Cenário | Massa de teste | Resultado esperado |
|---|---|---|
| Login válido | CPF válido, senha correta e PIN correto | Usuário acessa a tela principal |
| CPF inválido | CPF inexistente ou em formato inválido | Acesso bloqueado |
| Senha inválida | CPF válido, senha errada e PIN correto | Acesso bloqueado |
| PIN inválido | CPF válido, senha correta e PIN errado | Acesso bloqueado |
| Campos vazios | Um ou mais campos sem preenchimento | Acesso bloqueado com alerta |

---

### AC02 — Teste de cadastro de dependente

**Modo de falha controlado:** MF02

**Descrição do teste:** Verificar se o sistema valida corretamente os dados obrigatórios do dependente antes de salvar o perfil.

| Cenário | Massa de teste | Resultado esperado |
|---|---|---|
| Cadastro válido | Nome apenas com letras e CPF válido | Dependente aparece na lista de pacientes |
| Nome inválido | Nome com números ou símbolos | Cadastro bloqueado |
| CPF inválido | CPF com menos de 11 dígitos ou dígito verificador inválido | Cadastro bloqueado |
| CPF duplicado | CPF já cadastrado para outro perfil | Cadastro bloqueado |
| Campo obrigatório vazio | Nome ou CPF vazio | Cadastro bloqueado com feedback de erro |

---

### AC03 — Teste de composição mínima do agendamento

**Modo de falha controlado:** MF03

**Descrição do teste:** Garantir que o formulário de consulta só permita o cadastro quando todos os campos obrigatórios forem informados.

**Campos obrigatórios avaliados:**

- Paciente;
- Local;
- Especialidade médica;
- Horário;
- Data selecionada.

**Resultado esperado:** o sistema deve impedir o cadastro quando algum campo obrigatório estiver ausente.

---

### AC04 — Teste de bloqueio de data passada

**Modo de falha controlado:** MF04

**Descrição do teste:** Validar que o sistema não permite criar consulta em data anterior à data atual.

| Cenário | Resultado esperado |
|---|---|
| Selecionar data passada | Sistema bloqueia o agendamento |
| Selecionar data atual | Sistema permite o agendamento, se os demais campos forem válidos |
| Selecionar data futura | Sistema permite o agendamento, se os demais campos forem válidos |

---

### AC05 — Teste de exibição da consulta no calendário

**Modo de falha controlado:** MF05

**Descrição do teste:** Confirmar que uma consulta cadastrada aparece corretamente no calendário.

**Passos do teste:**

1. Acessar o sistema com usuário válido.
2. Selecionar uma data futura.
3. Cadastrar consulta com paciente, local, especialidade e horário.
4. Retornar ao calendário.
5. Verificar se a data está destacada.
6. Clicar na data destacada.
7. Conferir se as informações exibidas são as mesmas cadastradas.

**Resultado esperado:** a data deve estar marcada visualmente e os dados exibidos devem corresponder ao agendamento criado.

---

### AC06 — Teste de edição de consulta

**Modo de falha controlado:** MF06

**Descrição do teste:** Verificar se a edição de uma consulta preserva os dados corretos e altera apenas os campos modificados pelo usuário.

**Passos do teste:**

1. Criar uma consulta válida.
2. Abrir a data correspondente no calendário.
3. Clicar em “Editar Consulta”.
4. Alterar o horário da consulta.
5. Salvar.
6. Reabrir a consulta e verificar o horário.
7. Repetir o teste alterando local, especialidade e paciente.

**Resultado esperado:** os campos alterados devem ser atualizados corretamente e os demais dados devem ser preservados.

---

### AC07 — Teste de desmarcação de consulta

**Modo de falha controlado:** MF07

**Descrição do teste:** Garantir que a ação “Desmarcar Consulta” remove apenas a consulta selecionada.

**Passos do teste:**

1. Criar uma consulta em uma data futura.
2. Selecionar a data marcada no calendário.
3. Clicar em “Desmarcar Consulta”.
4. Confirmar que os dados da consulta foram removidos.
5. Verificar se a data voltou ao estado visual padrão.

**Resultado esperado:** a consulta selecionada deve ser apagada e a data não deve permanecer destacada.

---

### AC08 — Teste da ferramenta de zoom

**Modo de falha controlado:** MF08

**Descrição do teste:** Verificar se a ferramenta de zoom aparece, funciona e mantém a interface acessível.

**Passos do teste:**

1. Acessar a tela principal.
2. Clicar no ícone de lupa.
3. Verificar se aparecem os botões de aumentar e reduzir zoom.
4. Aplicar aumento de zoom.
5. Aplicar redução de zoom.
6. Verificar se calendário, textos e botões continuam legíveis e utilizáveis.

**Resultado esperado:** a ferramenta deve alterar o zoom da interface sem esconder informações importantes ou impedir a navegação.

---

### AC09 — Teste de validação de CPF do responsável

**Modo de falha controlado:** MF09

**Descrição do teste:** Verificar se o sistema impede o cadastro de responsável com CPF inválido.

| Cenário | Resultado esperado |
|---|---|
| CPF válido | Cadastro permitido |
| CPF incompleto | Cadastro bloqueado |
| CPF com letras | Cadastro bloqueado |
| CPF com números repetidos | Cadastro bloqueado |
| CPF com dígito verificador inválido | Cadastro bloqueado |

---

### AC10 — Teste de unicidade do CPF

**Modo de falha controlado:** MF10

**Descrição do teste:** Validar que um CPF já cadastrado não pode ser utilizado novamente por outro responsável.

**Passos do teste:**

1. Criar uma conta com CPF válido.
2. Sair do sistema.
3. Tentar criar nova conta usando o mesmo CPF.
4. Verificar se o sistema impede a duplicidade.

**Resultado esperado:** o sistema deve bloquear o cadastro duplicado e apresentar mensagem informando que o CPF já está cadastrado.

---

### AC11 — Teste de validação de senha

**Modo de falha controlado:** MF11

**Descrição do teste:** Verificar se o cadastro de usuário aceita apenas senha válida e confirmação correspondente.

| Cenário | Resultado esperado |
|---|---|
| Senha válida e confirmação igual | Cadastro permitido |
| Senha vazia | Cadastro bloqueado |
| Senha muito curta | Cadastro bloqueado |
| Confirmação diferente da senha | Cadastro bloqueado |

---

### AC12 — Teste de validação de PIN

**Modo de falha controlado:** MF12

**Descrição do teste:** Verificar se o PIN é obrigatório e se aceita apenas formato válido.

| Cenário | Resultado esperado |
|---|---|
| PIN válido | Cadastro permitido |
| PIN vazio | Cadastro bloqueado |
| PIN com letras | Cadastro bloqueado |
| PIN fora do tamanho esperado | Cadastro bloqueado |

---

### AC13 — Teste de vínculo da consulta ao paciente selecionado

**Modo de falha controlado:** MF13

**Descrição do teste:** Garantir que a consulta seja vinculada ao paciente escolhido pelo usuário.

**Passos do teste:**

1. Cadastrar um responsável.
2. Cadastrar pelo menos um dependente.
3. Criar uma consulta selecionando o responsável como paciente.
4. Criar outra consulta selecionando o dependente como paciente.
5. Abrir os detalhes das consultas cadastradas.
6. Conferir se cada consulta está associada ao paciente correto.

**Resultado esperado:** cada consulta deve exibir exatamente o paciente selecionado no momento do cadastro.

---

### AC14 — Teste de exibição dos dependentes no agendamento

**Modo de falha controlado:** MF14

**Descrição do teste:** Verificar se dependentes cadastrados aparecem como opção no formulário de agendamento.

**Passos do teste:**

1. Criar ou acessar uma conta de responsável.
2. Cadastrar um dependente.
3. Abrir o formulário de adicionar consulta.
4. Verificar a lista de pacientes disponíveis.

**Resultado esperado:** o dependente cadastrado deve aparecer na lista de seleção de paciente.

---

### AC15 — Teste de validação do horário da consulta

**Modo de falha controlado:** MF15

**Descrição do teste:** Garantir que o sistema aceite apenas horários válidos.

| Cenário | Resultado esperado |
|---|---|
| Horário válido | Consulta cadastrada |
| Horário vazio | Cadastro bloqueado |
| Horário incompleto | Cadastro bloqueado |
| Horário em formato inválido | Cadastro bloqueado |

---

### AC16 — Teste de exibição dos detalhes da consulta selecionada

**Modo de falha controlado:** MF16

**Descrição do teste:** Verificar se o sistema exibe os detalhes corretos ao selecionar uma data com consulta.

**Passos do teste:**

1. Criar consulta em uma data futura.
2. Criar outra consulta em uma segunda data futura.
3. Clicar na primeira data.
4. Conferir paciente, local, especialidade e horário.
5. Clicar na segunda data.
6. Conferir paciente, local, especialidade e horário.

**Resultado esperado:** cada data deve exibir somente os dados da consulta cadastrada nela.

---

### AC17 — Teste de persistência após recarregar a página

**Modo de falha controlado:** MF17

**Descrição do teste:** Verificar se uma consulta cadastrada permanece salva após atualização da página.

**Passos do teste:**

1. Criar uma consulta válida.
2. Confirmar que ela aparece no calendário.
3. Atualizar a página do navegador.
4. Verificar novamente o calendário.
5. Abrir a data da consulta e conferir os dados.

**Resultado esperado:** a consulta deve permanecer salva e visível após o recarregamento da página.

---

### AC18 — Teste de múltiplas consultas em datas diferentes

**Modo de falha controlado:** MF18

**Descrição do teste:** Garantir que a criação de uma nova consulta não sobrescreva consultas anteriores.

**Passos do teste:**

1. Criar uma consulta na primeira data.
2. Criar uma consulta em uma segunda data.
3. Criar uma consulta em uma terceira data.
4. Retornar ao calendário.
5. Verificar se as três datas continuam marcadas.
6. Conferir os dados de cada consulta.

**Resultado esperado:** todas as consultas devem permanecer salvas corretamente, sem substituição indevida.

---

### AC19 — Teste de mensagens de erro

**Modo de falha controlado:** MF19

**Descrição do teste:** Verificar se o sistema apresenta mensagens claras quando uma ação inválida é executada.

**Cenários mínimos:**

| Ação inválida | Resultado esperado |
|---|---|
| Cadastro com CPF inválido | Mensagem informando CPF inválido |
| Cadastro com campo obrigatório vazio | Mensagem informando preenchimento obrigatório |
| Agendamento sem horário | Mensagem informando necessidade de horário |
| Login com credenciais inválidas | Mensagem informando dados incorretos |

---

### AC20 — Teste de navegação entre telas

**Modo de falha controlado:** MF20

**Descrição do teste:** Verificar se os principais botões e links do sistema direcionam corretamente o usuário.

**Itens testados:**

- Botão de login;
- Botão de cadastro;
- Botão de voltar;
- Acesso ao calendário;
- Botão de adicionar consulta;
- Botão de editar consulta;
- Botão de desmarcar consulta.

**Resultado esperado:** todos os botões devem executar a ação correta ou direcionar o usuário para a tela esperada.

## 4. Rastreabilidade entre FMEA e testes

| Modo de falha | Ação de controle | Tipo de teste |
|---|---|---|
| MF01 | AC01 | Teste funcional de autenticação |
| MF02 | AC02 | Teste de validação de cadastro de dependente |
| MF03 | AC03 | Teste de validação de formulário |
| MF04 | AC04 | Teste de regra de negócio |
| MF05 | AC05 | Teste funcional de calendário |
| MF06 | AC06 | Teste funcional de edição |
| MF07 | AC07 | Teste funcional de exclusão/cancelamento |
| MF08 | AC08 | Teste de acessibilidade/interface |
| MF09 | AC09 | Teste de validação de CPF |
| MF10 | AC10 | Teste de unicidade de cadastro |
| MF11 | AC11 | Teste de validação de senha |
| MF12 | AC12 | Teste de validação de PIN |
| MF13 | AC13 | Teste de vínculo entre paciente e consulta |
| MF14 | AC14 | Teste de carregamento de dados no formulário |
| MF15 | AC15 | Teste de validação de horário |
| MF16 | AC16 | Teste de exibição de detalhes da consulta |
| MF17 | AC17 | Teste de persistência de dados |
| MF18 | AC18 | Teste de múltiplos registros |
| MF19 | AC19 | Teste de mensagens de erro |
| MF20 | AC20 | Teste de navegação |

## 5. Conclusão

As ações de controle propostas têm o objetivo de reduzir os riscos identificados na FMEA por meio de testes diretamente relacionados aos comportamentos esperados do produto.

Os testes priorizam os pontos de maior impacto para o usuário: autenticação segura, cadastro correto de responsáveis e dependentes, criação válida de consultas, vínculo correto entre paciente e consulta, exibição confiável no calendário, persistência dos dados, edição, desmarcação, mensagens de erro e acessibilidade visual.

Como o grupo possui 4 integrantes, foram definidos 20 modos de falha, atendendo ao critério de 5 modos de falha por integrante.