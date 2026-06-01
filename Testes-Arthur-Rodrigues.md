# Relatório de Testes de UI - Arthur Rodrigues

## Páginas relacionadas

| Conteúdo | Página |
|---|---|
| Requisitos funcionais usados como base dos testes | [Requisitos Funcionais](Requisitos-Funcionais) |
| Modelo geral de caso de teste | [Modelo de Caso de Teste](Modelo-de-Caso-de-Teste) |
| Rastreabilidade e monitoramento | [Monitoramento e Rastreabilidade](Monitoramento-Rastreabilidade) |
| Tabela de decisão e casos derivados de autenticação | [CT-TD-01 - Decisão de autenticação do usuário](CT-TD-01-—-Decisão-de-autenticação-do-usuário) |
| Tabela de decisão e casos derivados de cadastro de dependente | [CT-TD-03 - Decisão de cadastro do dependente](CT-TD-03-—-Decisão-de-cadastro-do-dependente) |

## Requisitos cobertos

| Requisito | Descrição resumida | Tabela de decisão / casos derivados | Caso de teste |
|---|---|---|---|
| RF01 - Gestão de Perfis | Cadastro e gerenciamento de dependentes do responsável | [CT-TD-03](CT-TD-03-—-Decisão-de-cadastro-do-dependente) | T-UI-06 |
| RF02 - Segurança e autenticação | Proteção de acesso às áreas restritas do sistema | [CT-TD-01](CT-TD-01-—-Decisão-de-autenticação-do-usuário) | T-UI-05 |

## Resumo da Execução

| Total de Testes | Aprovados | Reprovados |
|:---:|:---:|:---:|
| 2 | 2 | 0 |

## Evidência de Execução

- **Arquivo de Execução (Scripts):** [testes_arthur_rodrigues.robot](https://github.com/enricotulio11/Projeto-Teste-de-Software/blob/main/testes/Arthur_Rodrigues/testes_arthur_rodrigues.robot)

### Artefatos Gerados

| Artefato | Descrição | Link |
|---|---|---|
| `log.html` | Logs detalhados da execução | [Abrir log.html](https://github.com/enricotulio11/Projeto-Teste-de-Software/blob/main/testes/Arthur_Rodrigues/log.html) |
| `report.html` | Relatório de alto nível | [Abrir report.html](https://github.com/enricotulio11/Projeto-Teste-de-Software/blob/main/testes/Arthur_Rodrigues/report.html) |
| `output.xml` | Dados estruturados da execução | [Abrir output.xml](https://github.com/enricotulio11/Projeto-Teste-de-Software/blob/main/testes/Arthur_Rodrigues/output.xml) |

---

## Tabela de Evidência de Casos de Teste

| ID do Teste | Requisito | Descrição do Caso de Teste | Página | Técnica de Modelagem | Resultado Esperado | Status |
|---|---|---|---|---|---|---|
| **T-UI-05** | RF02 | Acessar dashboard sem autenticação redireciona para login | `/dashboard` | Grafo Causa-Efeito | URL muda para `/login` automaticamente | Aprovado |
| **T-UI-06** | RF01 | Gerenciar dependentes: adicionar novo dependente | `/dependentes` | Grafo Causa-Efeito | Página de dependentes carrega com header correto e lista visível | Aprovado |

---

## Detalhamento dos Casos de Teste

### T-UI-05 - Acessar dashboard sem autenticação redireciona para login

- **Requisito relacionado:** RF02 - Segurança e autenticação
- **Página:** `/dashboard`
- **Técnica de Modelagem:** Grafo Causa-Efeito
- **Responsável:** Arthur Rodrigues

#### Passos Executados

```robot
*** Test Cases ***
Dashboard Sem Login Redireciona Para Login
    Open Browser    http://localhost:5173/dashboard    Chrome
    Wait Until Location Is    http://localhost:5173/login
    Close Browser
```

- **Resultado esperado:** URL muda para `/login` automaticamente, validando a proteção de rota.
- **Resultado obtido:** O comportamento ocorreu conforme esperado. Teste aprovado.

---

### T-UI-06 - Gerenciar dependentes: adicionar novo dependente

- **Requisito relacionado:** RF01 - Gestão de Perfis
- **Página:** `/dependentes`
- **Técnica de Modelagem:** Grafo Causa-Efeito
- **Responsável:** Arthur Rodrigues

#### Passos Executados

```robot
*** Test Cases ***
Adicionar Dependente Valido
    Open Browser    http://localhost:5173/login    Chrome
    Wait Until Element Is Visible    id=cpf    10s
    Input Text      id=cpf        12345678901
    Input Text      id=password   123456
    Click Button    xpath=//button[@type='submit']
    Wait Until Location Is    http://localhost:5173/dashboard    10s
    Wait Until Element Is Visible    xpath=//button[contains(., 'Gerenciar Dependentes')]    10s
    Click Button    xpath=//button[contains(., 'Gerenciar Dependentes')]
    Wait Until Location Is    http://localhost:5173/dependentes    10s
    Wait Until Element Is Visible    xpath=//h1[contains(text(),'Gerenciar Dependentes')]    10s
    Click Button    xpath=//button[contains(., 'Adicionar Dependente')]
    Wait Until Element Is Visible    id=name    10s
    Input Text      id=name           Neymar da Silva
    Input Text      id=cpf            15060769046
    Input Text      id=dateOfBirth    2010-05-15
    Click Element   xpath=//button[@id='relationship']
    Wait Until Element Is Visible    xpath=//div[@role='option' and contains(., 'Filho')]    10s
    Click Element   xpath=//div[@role='option' and contains(., 'Filho')]
    Click Button    xpath=//button[contains(., 'Salvar Perfil')]
    Wait Until Page Contains    cadastrado com sucesso    10s
    Wait Until Page Contains    Neymar da Silva    10s
    Close Browser
```

- **Resultado esperado:** Página de dependentes carrega com header correto e lista visível mostrando o novo dependente.
- **Resultado obtido:** O comportamento ocorreu conforme esperado. Teste aprovado.
