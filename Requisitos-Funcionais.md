# RF01 - Gestão de Perfis

**Descrição:** O sistema deve permitir o cadastro do usuário principal (responsável) e também de seus dependentes.

**Classificação:** Funcional

**Referência:** RdN01; HdU01

## Critérios de Aceite (Gherkin)

### Cenário A: Cadastrar um dependente com sucesso

**Dado que** já criei meu usuário principal (responsável)  
**Quando** seleciono a opção de adicionar dependente e preencho os campos nome (apenas letras) e CPF válido  
**E** clico em "Salvar Perfil"  
**Então** o perfil do dependente deve aparecer na lista de seleção de pacientes.

### Cenário B: Cadastrar um dependente com falha

**Dado que** já criei meu usuário principal (responsável)  
**Quando** seleciono a opção de adicionar dependente e deixo de preencher algum dos campos obrigatórios (nome ou CPF válido)  
**E** clico em "Salvar Perfil"  
**Então** o perfil não deve aparecer na lista de seleção de pacientes  
**E** devo receber uma mensagem informando o erro.

---

# RF02 - Segurança e Autenticação

**Descrição:** O sistema deve solicitar CPF, senha e PIN para autenticação do usuário.

**Classificação:** Funcional

**Referência:** RdN03; HdU02

## Critérios de Aceite (Gherkin)

### Cenário A: Acessar conta com sucesso

**Dado que** possuo uma conta cadastrada  
**Quando** preencho corretamente os campos CPF, senha e PIN  
**E** clico em "Acessar"  
**Então** devo ser redirecionado para a tela principal da aplicação.

### Cenário B: Acessar conta com falha

**Dado que** possuo uma conta cadastrada  
**Quando** preencho incorretamente os campos CPF, senha ou PIN, ou deixo algum deles em branco  
**E** clico em "Acessar"  
**Então** devo ser impedido de acessar o sistema  
**E** devo receber a mensagem: "CPF, senha ou PIN incorretos".

---

# RF03 - Calendário e Tela Principal

**Descrição:** O sistema deve apresentar uma interface principal contendo um calendário para gerenciamento de consultas.

**Classificação:** Funcional

**Referência:** RdN05; HdU03

## Critérios de Aceite (Gherkin)

### Cenário A: Visualizar calendário sem consultas agendadas

**Dado que** concluí a autenticação ou criação de conta  
**Quando** acesso a tela principal e seleciono uma data sem marcações  
**Então** deve ser exibido um formulário para cadastro de consulta naquela data.

### Cenário B: Visualizar calendário com consultas agendadas

**Dado que** concluí a autenticação ou criação de conta  
**Quando** acesso a tela principal e seleciono uma data marcada no calendário  
**Então** devem ser exibidas as informações da consulta cadastrada para aquela data.

---

# RF04 - Ferramenta de Zoom

**Descrição:** O sistema deve disponibilizar uma ferramenta de zoom acessível por meio de um ícone de lupa localizado no canto inferior direito da tela.

**Classificação:** Funcional

**Referência:** RdN05; HdU03

## Critérios de Aceite (Gherkin)

### Cenário A: Exibir controles de zoom

**Dado que** estou navegando pela interface do sistema  
**Quando** clico no ícone da lupa  
**Então** deve ser exibida uma interface contendo os botões "+" e "-" para aumentar ou reduzir o zoom da tela.

### Cenário B: Ocultar controles de zoom

**Dado que** os controles de zoom estão visíveis  
**Quando** clico novamente no ícone da lupa  
**Então** a interface de zoom deve ser ocultada.

---

# RF05 - Formulário de Agendamento de Consulta

**Descrição:** O sistema deve apresentar um formulário para agendamento de consultas contendo os campos paciente, local, especialidade médica e horário.

**Classificação:** Funcional

**Referência:** RdN04; RdN08; HdU04

## Critérios de Aceite (Gherkin)

### Cenário A: Agendar uma consulta

**Dado que** estou navegando pelo calendário  
**Quando** seleciono uma data disponível  
**Então** deve ser exibido um formulário contendo os campos paciente, local, especialidade e horário  
**E** ao clicar em "Marcar Consulta"  
**Então** a consulta deve ser cadastrada com sucesso  
**E** uma mensagem de confirmação deve ser apresentada.

### Cenário B: Editar uma consulta agendada

**Dado que** existe uma consulta cadastrada em determinada data  
**Quando** seleciono essa data  
**E** clico em "Editar Consulta"  
**Então** o formulário deve ser exibido com os dados previamente preenchidos  
**E** deve permitir a alteração das informações.

---

# RF06 - Visualizar e Desmarcar Consulta

**Descrição:** O sistema deve destacar visualmente as datas que possuem consultas agendadas e permitir sua visualização, edição ou remoção.

**Classificação:** Funcional

**Referência:** RdN07; HdU05

## Critérios de Aceite (Gherkin)

### Cenário A: Desmarcar uma consulta

**Dado que** existe uma consulta agendada  
**Quando** seleciono a data correspondente  
**E** clico em "Desmarcar Consulta"  
**Então** os dados da consulta devem ser removidos  
**E** a data deve voltar à aparência padrão do calendário.

---

# RNF01 - Acessibilidade

**Descrição:** O sistema deve seguir diretrizes básicas de acessibilidade, incluindo as recomendações da WCAG para contraste entre texto e fundo.

**Classificação:** Não Funcional

**Referência:** RdN05; HdU03
