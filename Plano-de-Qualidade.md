1) Atributos de qualidade relevantes
> Atributo -- Justificativa

* Adequação Funcional - Esperamos que nosso software atenda as necessidades pelas quais ele foi planejado a solucionar (visualizar, agendar e marcar);
* Capacidade de interação (com foco nos sub-atributos: inclusão, facilidade de aprendizado e operabilidade) - O sistema contará com diversas ferramentas que visam tornar o seu uso mais simplificado e dinâmico para atender qualquer pessoa independente de sua capacidade técnica;
* Confiabilidade - É esperado do nosso sistema que, a partir do momento que uma consulta foi marcada ela permanecerá marcada para o usuário;
* Segurança - Diante o atual contexto da sensibilidade de dados, sobretudo, dados sensíveis como os médicos que serão tratatos pelo nosso sistema, faz-se necessário respeitar os padrões indicados pela LGPD, para se garantir o acesso seguro da conta de cada usuário.

2) Metas quantitativas
> Atributo -- Descrição/Quantificação
* Taxa de Sucesso - Esperamos que por meio da nossa plataforma intuitiva e de simples manuseio **pelo menos 70% dos usuários**, mesmo os dependentes sejam capazes de agendar suas consultas sem a ajuda de um terceiro;
* Totalidade de informações - Como o usuário não preencherá nada, mas selecionará, é necessário que sejam apresentados **todas as opções possíveis** no formulário, ou seja, 100% dos casos possíveis.
* Persistência de dados - As informações cadastradas no calendário de cada usuário devem permanecer cadastradas mesmo que ele saia da aplicação, nesse contexto, 100% do que foi escrito em determinada data deve persistir escrito quando o usuário reentrar no sistema.
* Acessos não Permitidos - O sistema deverá ter uma taxa de 0% de acessos permitidos com PIN incorreto.

***
3) Metodologias para validação dos índices obtidos
Conforme pesquisado e apontado pelo código ISO 25010, usaremos algumas métricas que apesar de simples, apontarão o quão bem nosso sistema entrega aquilo que foi planejado a ser fornecido por ele.
Usaremos as seguintes metodologias:
A| Inspeção - Através da revisão de grupo, esperamos simular a famosa revisão por pares na qual um membro da equipe revisará inicialmente a documentação realizada, para se garantir que não existem erros lógicos e garantir uniformidade entre o que foi discutido e planejado e o que está sendo escrito e futuramente codificado.
B| Testes "CAIXA PRETA" - Desejamos realizar testes puramente sobre o código para garantir que as regras de negócio e restrições que pensamos estejam sendo bem aplicadas. Um exemplo disso seria testar a aceitação da função de autenticação ao se colocar 5 digitos ao invés de 4 que eram esperados.
C| Testes de Usabilidade - Espera-se do sistema uma interface intuitiva e de fácil aprendizado por tratar-se de um público alvo de pessoas idosas e de dificuldade técnica quanto a tecnologias. 

***
4) Ferramentas de mediação
Para se averiguar quantificadamente as metas e métricas citadas anteriormente, usaremos das seguintes ferramentas:
A| Google Lighthouse - Fornecida gratuitamente pelo Chrome medirá a acessibilidade e desempenho de nosso sistema em parâmetros que vão de 0 a 100.
B| Extensão "WAVE" - Também é fornecida pelo navegador, mas no formato de uma extensão e aponta erros de contraste e tamanho de fonte.
C| GitHub Issues - Ferramenta própria do Github que pode ser usada para registrar os bugs encontrados.

***
5) Métodos mais utilizados em um contexto profissional
Apesar de recomendados, os métodos que serão citados a seguir são de maior complexidade e custo para se realizar e portanto, impossibilita sua aplicação em nosso atual projeto, mas ainda podemos aplicá-los teoricamente confira:
A| Testes de Carga - Estes são comumentemente usados para medir a confiabilidade de um determinado sistema e em nosso caso, simularia o acesso simultâneo de 1.000 usuários por exemplo e então, se avaliaria se houve perda de desempenho por parte do software.
B| Eye Tracking - Apesar de recente, este é muito utilizado pois faz uso de câmeras que rastream o movimento dos olhos e, em nosso caso, simularíamos se o posicionamento e dimensão dos botões e apresentação das informações é compatível com as expectativas do usuário idoso.