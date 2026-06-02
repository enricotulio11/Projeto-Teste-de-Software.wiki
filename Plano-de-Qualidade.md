# 1. Atributos de Qualidade Relevantes

> **Atributo — Justificativa**

* **Adequação Funcional:** Espera-se que o sistema atenda plenamente às necessidades para as quais foi desenvolvido, permitindo ao usuário visualizar, agendar e gerenciar consultas de forma eficiente.

* **Capacidade de Interação** *(com foco nos subatributos inclusão, facilidade de aprendizado e operabilidade):* O sistema contará com recursos que tornem sua utilização simples, intuitiva e acessível, possibilitando que usuários com diferentes níveis de conhecimento tecnológico consigam utilizá-lo sem dificuldades.

* **Confiabilidade:** Espera-se que todas as informações cadastradas pelos usuários sejam mantidas corretamente, garantindo que consultas agendadas permaneçam registradas até que sejam alteradas ou removidas pelo próprio usuário.

* **Segurança:** Considerando a sensibilidade dos dados tratados pelo sistema, especialmente informações relacionadas à saúde, é fundamental seguir as diretrizes estabelecidas pela LGPD, garantindo a proteção dos dados e o acesso seguro às contas dos usuários.

---

# 2. Metas Quantitativas

> **Atributo — Descrição / Quantificação**

* **Taxa de Sucesso:** Espera-se que, por meio de uma interface intuitiva e de fácil utilização, pelo menos **70% dos usuários** consigam agendar consultas sem auxílio de terceiros.

* **Totalidade das Informações:** O sistema deverá disponibilizar **100% das opções aplicáveis** nos formulários de cadastro e agendamento, garantindo que todas as alternativas previstas estejam disponíveis para seleção.

* **Persistência de Dados:** Todas as informações cadastradas pelos usuários deverão permanecer armazenadas após o encerramento da sessão. Dessa forma, **100% dos dados registrados** deverão permanecer disponíveis quando o usuário acessar novamente o sistema.

* **Acessos Não Autorizados:** O sistema deverá apresentar uma taxa de **0% de acessos bem-sucedidos** quando houver inserção incorreta do PIN de autenticação.

---

# 3. Metodologias para Validação dos Índices Obtidos

Com base nas recomendações da norma ISO/IEC 25010, serão utilizadas metodologias que permitam avaliar de forma objetiva a qualidade do sistema desenvolvido.

As seguintes abordagens serão adotadas:

### A) Inspeção

Por meio de revisões realizadas pelos membros da equipe, será aplicada uma abordagem semelhante à revisão por pares. O objetivo é identificar inconsistências, erros lógicos e garantir que a documentação esteja alinhada aos requisitos definidos durante o planejamento do projeto.

### B) Testes de Caixa Preta

Serão realizados testes focados na validação das regras de negócio e restrições do sistema, sem considerar sua implementação interna. Como exemplo, será verificado se o sistema impede a autenticação quando o usuário informa um PIN com quantidade incorreta de dígitos.

### C) Testes de Usabilidade

Serão conduzidos testes com foco na facilidade de uso, aprendizado e navegação da aplicação. Esses testes são especialmente importantes devido ao público-alvo do sistema, que pode incluir usuários idosos ou com pouca familiaridade com tecnologias digitais.

---

# 4. Ferramentas de Medição

Para avaliar quantitativamente as métricas e metas estabelecidas, serão utilizadas as seguintes ferramentas:

### A) Google Lighthouse

Ferramenta gratuita disponibilizada pelo navegador Google Chrome, utilizada para avaliar aspectos como acessibilidade, desempenho e boas práticas de desenvolvimento. Os resultados são apresentados em uma escala de 0 a 100.

### B) WAVE (Web Accessibility Evaluation Tool)

Extensão voltada para avaliação de acessibilidade em aplicações web, capaz de identificar problemas relacionados a contraste de cores, tamanho de fonte, estrutura semântica e outros critérios de acessibilidade.

### C) GitHub Issues

Ferramenta integrada ao GitHub utilizada para registrar, acompanhar e gerenciar falhas, melhorias e correções identificadas durante o desenvolvimento e testes do sistema.

---

# 5. Métodos Utilizados em Contextos Profissionais

Embora os métodos apresentados a seguir sejam amplamente utilizados em ambientes profissionais, sua aplicação prática neste projeto é limitada devido à complexidade técnica, ao tempo disponível e aos recursos necessários. Ainda assim, eles podem ser considerados teoricamente como referência.

### A) Testes de Carga

São utilizados para avaliar o desempenho e a confiabilidade de um sistema sob condições de uso intenso. Em um cenário hipotético, poderiam ser simulados acessos simultâneos de 1.000 usuários para verificar possíveis quedas de desempenho ou falhas operacionais.

### B) Eye Tracking

Técnica que utiliza dispositivos de rastreamento ocular para analisar o comportamento visual dos usuários durante a interação com uma interface. No contexto deste projeto, essa metodologia poderia auxiliar na validação do posicionamento dos elementos da interface, verificando se os componentes visuais estão adequados às necessidades e expectativas de usuários idosos.
