# Controle de Risco

## 1. Objetivo

Esta página apresenta as ações de controle baseadas em teste para os modos de falha identificados na análise FMEA do produto MedAgenda.

Cada ação de controle está associada a um modo de falha e descreve, de forma sucinta, o teste necessário para reduzir ou detectar o risco antes da entrega do produto.

## 2. Ações de controle baseadas em teste

| ID da ação | Modo de falha controlado | Descrição sucinta do teste | Resultado esperado |
|---|---|---|---|
| AC01 | MF01 — O sistema permite login com CPF, senha ou PIN inválidos | Executar testes de login informando: credenciais corretas; CPF inválido; senha inválida; PIN inválido; campos vazios; e combinações parcialmente corretas | O sistema deve permitir acesso apenas quando CPF, senha e PIN forem válidos. Nos demais casos, deve bloquear o acesso e apresentar mensagem de erro |
| AC02 | MF02 — O sistema aceita dependente com CPF inválido, duplicado ou nome inválido | Tentar cadastrar dependente com dados válidos, CPF inválido, CPF duplicado, nome com números/símbolos e campos obrigatórios vazios | O sistema deve salvar apenas dependentes com nome válido, CPF válido e CPF não duplicado |
| AC03 | MF03 — O sistema permite agendamento sem paciente, local, especialidade ou horário | Tentar marcar consulta deixando, individualmente, cada campo obrigatório vazio: paciente, local, especialidade e horário | O sistema deve impedir o cadastro incompleto e informar ao usuário quais campos precisam ser preenchidos |
| AC04 | MF04 — O sistema permite marcar consulta em data anterior à data atual | Selecionar uma data passada no calendário e tentar confirmar o agendamento. Repetir o teste com data atual e data futura | O sistema deve bloquear datas passadas e permitir apenas datas válidas conforme a regra do produto |
| AC05 | MF05 — Data com consulta marcada não aparece destacada ou exibe informação incorreta | Criar uma consulta com paciente, local, especialidade e horário. Depois, retornar ao calendário e verificar se a data está destacada e se os dados apresentados correspondem ao cadastro | A data com consulta deve aparecer visualmente destacada e, ao ser selecionada, deve exibir as informações corretas da consulta |
| AC06 | MF06 — O sistema altera dados incorretos ou perde informações durante a edição da consulta | Criar uma consulta, abrir a edição, alterar paciente, local, especialidade e horário separadamente, salvar e consultar novamente os dados | O sistema deve manter os dados não alterados e atualizar corretamente apenas os campos editados |
| AC07 | MF07 — O sistema não remove a consulta ou remove consulta diferente da selecionada | Criar uma consulta, selecionar a data marcada, clicar em “Desmarcar Consulta” e verificar se a consulta foi removida. Repetir o teste quando houver mais de uma consulta em datas diferentes | Apenas a consulta selecionada deve ser removida, e a data deve voltar ao estado visual padrão |
| AC08 | MF08 — A ferramenta de zoom não funciona ou prejudica a navegação | Acionar o ícone de lupa, aplicar aumento e redução de zoom e verificar se os elementos continuam legíveis e utilizáveis | A ferramenta deve abrir corretamente, aplicar zoom positivo e negativo e manter a interface navegável |

## 3. Detalhamento dos testes de controle

### AC01 — Teste de autenticação com CPF, senha e PIN

**Modo de falha controlado:** MF01  
**Descrição do teste:** Validar que o sistema só permite acesso quando os três fatores informados pelo usuário estão corretos: CPF, senha e PIN.

**Cenários mínimos:**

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

**Cenários mínimos:**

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

**Resultado esperado:** o botão de confirmação deve impedir ou rejeitar o envio quando algum campo obrigatório estiver ausente.

---

### AC04 — Teste de bloqueio de data passada

**Modo de falha controlado:** MF04  
**Descrição do teste:** Validar que o sistema não permite criar consulta em data anterior à data atual.

**Cenários mínimos:**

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

## 4. Rastreabilidade entre FMEA e testes

| Modo de falha | Ação de controle | Tipo de teste |
|---|---|---|
| MF01 | AC01 | Teste funcional de autenticação |
| MF02 | AC02 | Teste de validação de cadastro |
| MF03 | AC03 | Teste de validação de formulário |
| MF04 | AC04 | Teste de regra de negócio |
| MF05 | AC05 | Teste funcional de calendário |
| MF06 | AC06 | Teste funcional de edição |
| MF07 | AC07 | Teste funcional de exclusão/cancelamento |
| MF08 | AC08 | Teste de acessibilidade/interface |

## 5. Conclusão

As ações de controle propostas têm o objetivo de reduzir os riscos identificados na FMEA por meio de testes diretamente relacionados aos comportamentos esperados do produto.

Os testes priorizam os pontos de maior impacto para o usuário: autenticação segura, cadastro correto de dependentes, criação válida de consultas, exibição confiável no calendário, edição, desmarcação e acessibilidade visual.