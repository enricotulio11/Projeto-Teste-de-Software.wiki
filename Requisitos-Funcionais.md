RF01 - Gestão de Perfis 
* Descrição: O sistema deve permitir que seja cadastrado além do usuário principal (responsável) também sejam cadastrados seus dependentes.
* Classificação: Funcional
* Referência: RdN01; HdU01
* *  Critérios de aceite GHERKIN: 
* * A) Cenário: Cadastrar um dependente com sucesso
* *   Dado que já criei meu usuário principal (responsável)
* *   Quando eu seleciono adicionar e preencho os espaços nome (apenas com letras) e um CPF (válido) para o dependente
* *   E clico em "Salvar Perfil"
* *   Então o perfil de "fulano" deve aparecer na lista de seleção de pacientes.
* * B) Cenário: Cadastrar um dependente com falha
* *   Dado que já criei meu usuário principal (responsável)
* *   Quando eu seleciono adicionar e não preencho algum dos espaços obrigatórios como : nome (apenas com letras) e CPF (válido) para o dependente
* *   E clico em "Salvar Perfil"
* *   Então o perfil de "fulano" não deve aparecer na lista de seleção de pacientes, bem como também receber um feedback do erro

***
RF02 - Segurança e autenticação
* Descrição: O sistema deve solicitar no login além do CPF e senha da conta, também o seu PIN.
* Classificação: Funcional
* Referência: RdN03; HdU02
* * Critérios de aceite GHERKIN: 
* * A) Cenário: Acessar conta com sucesso
* *    Dado que já possuo conta cadastrada
* *    Quando eu preencho os espaços apresentados no login (CPF, senha e PIN) corretamente
* *    E clico em "Acessar"
* *    Então o devo ser redirecionado para tela principal da aplicação
* * B) Cenário: Acessar conta com falha
* *    Dado que já possuo conta cadastrada
* *    Quando eu preencho os espaços apresentados no login (CPF, senha e PIN) incorretamente ou deixo de preencher qualquer um deles
* *    E clico em "Acessar"
* *    Então o devo ser impedido de aceder o sistema e receber um alerta com a mensagem de "CPF, Senha ou PIN incorretos"

***
RF03 - Calendário e main page
* Descrição: O sistema apresentará a tela principal, a qual corresponde a interface de calendário no espaço disponível
* Classificação: Funcional
* Referência: RdN05; HdU03
* * Critérios de aceite GHERKIN: 
* * A) Cenário: Visualizar o calendário e dias específicos sem nada marcado
* *    Dado que já passei pela autenticação e/ou criação de conta
* *    Quando sou redirecionado para a tela principal posso navegar pelo calendário apresentado e selecionar uma data
* *    E ao clicar em uma determinada data
* *    Então será aberto um formulário para cadastro de uma consulta para aquele dia
* * B) Cenário: Visualizar o calendário e dias específicos com algo marcado
* *    Dado que já passei pela autenticação e/ou criação de conta
* *    Quando sou redirecionado posso navegar pelo calendário apresentado e selecionar uma data demarcada por cor diferente
* *    E ao clicar nesta data demarcada
* *    Então será apresentada as informações que foram adicionadas àquela data

***
RF04 - Ferramenta de Zoom
* Descrição: O sistema apresentará na tela principal no canto inferior direito ao do calendário o ícone de uma lupa que ao ser selecionada fornecerá uma interface com + para aumento de "zoom" e - para redução de "zoom"
* Classificação: Funcional
* Referência: RdN05; HdU03
* * Critérios de aceite GHERKIN: 
* * A) Cenário: Selecionar o ícone da lupa
* *    Dado que me deparei com um ícone de lupa no canto inferior direito enquanto navegava pela interface
* *    Quando aproximo o mouse deste, ele muda visualmente
* *    E ao clicar no ícone
* *    Então surgirá uma pequena interface com os ícones + e - para respectivamente aumentar e reduzir o zoom aplicado na tela
* * B) Cenário: Desselecionar o ícone da lupa
* *    Dado que estou com o ícone da lupa pressionado
* *    Quando novamente me aproximo o mouse deste, ele muda visualmente
* *    E ao clicar no ícone
* *    Então a pequena interface com os ícones + e - desaparecerá

***
RF05 - Formulário de agendamento de consulta
* Descrição: O software apresentará ao usuário um formulário que solicitará a seleção de paciente (responsável ou dependentes), local (limitado a cidades), especialidade médica (ortopedia, odontologia e etc) e horário de início previsto (delimitado por horas - 00:00 a 23:00)
* Classificação: Funcional
* Referência: RdN04, RdN08; HdU04
* * Critérios de aceite GHERKIN: 
* * A) Cenário: Clicar em uma data sem marcação do sistema
* *    Dado que estou navegando na interface de calendário e encontro a data para a qual desejo marcar minha consulta
* *    Quando seleciono a data será apresentado um formulário solicitando a seleção de: paciente, local, especialidade e data
* *    E ao clicar "Marcar consulta"
* *    Então o formulário ficará oculto e será retornada uma mensagem de sucesso no cadastro de determinada consulta
* * B) Cenário: Clicar em uma data com marcação do sistema
* *    Dado que finalizei o formulário, mas notei que alguma das informações estava incorreta
* *    Quando seleciono a data serão apresentadas as informações da consulta previamente marcada
* *    E ao clicar "Editar consulta"
* *    Então o formulário deve permitir a edição dos campos mantendo os dados previamente inseridos.

***
RF06 - Visualizar e desmarcar consulta marcada
* Descrição: O software demarcará com tonalidade diferente do padrão as datas para as quais já existem consultas marcadas e ao selecionar nestas, serão apresentadas as informações para a mesma, além dos seguintes botões "Editar Consulta" e "Desmarcar Consulta"
* Classificação: Funcional
* Referência: RdN07; HdU05
* * Critérios de aceite GHERKIN: 
* * A) Cenário: Clicar em uma data com marcação do sistema
* *    Dado que preciso desmarcar uma consulta por motivos de força maior
* *    Quando seleciono a data serão apresentadas as informações da consulta previamente marcada
* *    E ao clicar "Desmarcar Consulta"
* *    Então as informações daquela data serão apagadas e a demarcação da determinada data voltará ao padrão

***
RNF01 - Acessibilidade
* Descrição: Será pensado pelo sistema algumas normas básicas de acessibilidade como o uso da padronização (WCAG) para contraste entre o texto e o fundo.
* Classificação: Não Funcional
* Referência: RdN05; HdU03
