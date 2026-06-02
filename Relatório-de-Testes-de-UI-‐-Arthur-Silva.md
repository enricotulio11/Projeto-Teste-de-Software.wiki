<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Relatório de Testes de UI - Arthur Silva</h1>
<h2>Páginas relacionadas</h2>

Conteúdo | Página
-- | --
Requisitos funcionais usados como base dos testes | Requisitos Funcionais
Modelo geral de caso de teste | Modelo de Caso de Teste
Rastreabilidade e monitoramento | Monitoramento e Rastreabilidade
Análise de valor limite aplicada ao cadastro de usuário | CT-AVL-01 - Cadastro de Usuário


<hr>
<h2>Detalhamento dos Casos de Teste</h2>
<h3>T-UI-03 - Cadastro com todos os campos válidos</h3>
<ul>
<li><strong>Requisito relacionado:</strong> RF03 - Cadastro de Usuário</li>
<li><strong>Página:</strong> <code>/cadastro</code></li>
<li><strong>Técnica de Modelagem:</strong> Análise de Valor Limite</li>
<li><strong>Responsável:</strong> Arthur Silva</li>
</ul>
<h4>Passos Executados</h4>
<pre><code class="language-robot">*** Test Cases ***
Cadastro Valido Redireciona Para Dashboard
    Open Browser    http://localhost:5173/cadastro    Chrome
    Input Text      id=name             Neymar Junior
    Input Text      id=cpf              65365293088
    Input Text      id=email            ney@email.com
    Input Text      id=password         abc123
    Input Text      id=confirmPassword  abc123
    Click Button    xpath=//button[@type='submit']
    Wait Until Location Is    http://localhost:5173/dashboard
    Close Browser
</code></pre>
<ul>
<li><strong>Resultado esperado:</strong> Conta criada com sucesso e redirecionamento para a página <code>/dashboard</code>.</li>
<li><strong>Resultado obtido:</strong> O comportamento ocorreu conforme esperado. Teste aprovado.</li>
</ul>
<hr>
<h3>T-UI-04 - Cadastro com senhas diferentes exibe erro de validação</h3>
<ul>
<li><strong>Requisito relacionado:</strong> RF03 - Cadastro de Usuário</li>
<li><strong>Página:</strong> <code>/cadastro</code></li>
<li><strong>Técnica de Modelagem:</strong> Análise de Valor Limite</li>
<li><strong>Responsável:</strong> Arthur Silva</li>
</ul>
<h4>Passos Executados</h4>
<pre><code class="language-robot">*** Test Cases ***
Cadastro Com Senhas Diferentes Exibe Erro
    Open Browser    http://localhost:5173/cadastro    Chrome
    Input Text      id=name             Neymar Junior
    Input Text      id=cpf              65365293088
    Input Text      id=email            ney@email.com
    Input Text      id=password         abc123
    Input Text      id=confirmPassword  abc456
    Click Button    xpath=//button[@type='submit']
    Wait Until Element Is Visible    xpath=//*[contains(text(),'As senhas não coincidem')]
    Close Browser
</code></pre>
<ul>
<li><strong>Resultado esperado:</strong> Mensagem "As senhas não coincidem" é visível; usuário permanece na página <code>/cadastro</code>.</li>
<li><strong>Resultado obtido:</strong> O comportamento ocorreu conforme esperado. Teste aprovado.</li>
</ul></body></html><!--EndFragment-->
</body>
</html># Relatório de Testes de UI - Arthur Silva

## Páginas relacionadas

| Conteúdo | Página |
|---|---|
| Requisitos funcionais usados como base dos testes | [[Requisitos Funcionais](https://claude.ai/chat/Requisitos-Funcionais)](Requisitos-Funcionais) |
| Modelo geral de caso de teste | [[Modelo de Caso de Teste](https://claude.ai/chat/Modelo-de-Caso-de-Teste)](Modelo-de-Caso-de-Teste) |
| Rastreabilidade e monitoramento | [[Monitoramento e Rastreabilidade](https://claude.ai/chat/Monitoramento-Rastreabilidade)](Monitoramento-Rastreabilidade) |
| Análise de valor limite aplicada ao cadastro de usuário | [[CT-AVL-01 - Cadastro de Usuário](https://claude.ai/chat/CT-AVL-01-%E2%80%94-Cadastro-de-Usu%C3%A1rio)](CT-AVL-01-—-Cadastro-de-Usuário) |

## Requisitos cobertos

| Requisito | Descrição resumida | Tabela de decisão / casos derivados | Caso de teste |
|---|---|---|---|
| RF03 - Cadastro de Usuário | Criação de conta de responsável com validação dos dados informados | [[CT-AVL-01](https://claude.ai/chat/CT-AVL-01-%E2%80%94-Cadastro-de-Usu%C3%A1rio)](CT-AVL-01-—-Cadastro-de-Usuário) | T-UI-03, T-UI-04 |

## Resumo da Execução

| Total de Testes | Aprovados | Reprovados |
|:---:|:---:|:---:|
| 2 | 2 | 0 |

## Evidência de Execução

- **Arquivo de Execução (Scripts):** [[testes_arthur_silva.robot](https://github.com/enricotulio11/Projeto-Teste-de-Software/blob/main/testes/Arthur_Silva/testes_arthur_silva.robot)](https://github.com/enricotulio11/Projeto-Teste-de-Software/blob/main/testes/Arthur_Silva/testes_arthur_silva.robot)

### Artefatos Gerados

| Artefato | Descrição | Link |
|---|---|---|
| `log.html` | Logs detalhados da execução | [[Abrir log.html](https://github.com/enricotulio11/Projeto-Teste-de-Software/blob/main/testes/Arthur_Silva/log.html)](https://github.com/enricotulio11/Projeto-Teste-de-Software/blob/main/testes/Arthur_Silva/log.html) |
| `report.html` | Relatório de alto nível | [[Abrir report.html](https://github.com/enricotulio11/Projeto-Teste-de-Software/blob/main/testes/Arthur_Silva/report.html)](https://github.com/enricotulio11/Projeto-Teste-de-Software/blob/main/testes/Arthur_Silva/report.html) |
| `output.xml` | Dados estruturados da execução | [[Abrir output.xml](https://github.com/enricotulio11/Projeto-Teste-de-Software/blob/main/testes/Arthur_Silva/output.xml)](https://github.com/enricotulio11/Projeto-Teste-de-Software/blob/main/testes/Arthur_Silva/output.xml) |

---

## Tabela de Evidência de Casos de Teste

| ID do Teste | Requisito | Descrição do Caso de Teste | Página | Técnica de Modelagem | Resultado Esperado | Status |
|---|---|---|---|---|---|---|
| **T-UI-03** | RF03 | Cadastro com todos os campos válidos | `/cadastro` | Análise de Valor Limite | Conta criada e redirecionamento para `/dashboard` | Aprovado |
| **T-UI-04** | RF03 | Cadastro com senhas diferentes exibe erro de validação | `/cadastro` | Análise de Valor Limite | Mensagem "As senhas não coincidem" exibida na página `/cadastro` | Aprovado |

---

## Detalhamento dos Casos de Teste

### T-UI-03 - Cadastro com todos os campos válidos

- **Requisito relacionado:** RF03 - Cadastro de Usuário
- **Página:** `/cadastro`
- **Técnica de Modelagem:** Análise de Valor Limite
- **Responsável:** Arthur Silva

#### Passos Executados

```robot
*** Test Cases ***
Cadastro Valido Redireciona Para Dashboard
    Open Browser    http://localhost:5173/cadastro    Chrome
    Input Text      id=name             Neymar Junior
    Input Text      id=cpf              65365293088
    Input Text      id=email            ney@email.com
    Input Text      id=password         abc123
    Input Text      id=confirmPassword  abc123
    Click Button    xpath=//button[@type='submit']
    Wait Until Location Is    http://localhost:5173/dashboard
    Close Browser
```

- **Resultado esperado:** Conta criada com sucesso e redirecionamento para a página `/dashboard`.
- **Resultado obtido:** O comportamento ocorreu conforme esperado. Teste aprovado.

---

### T-UI-04 - Cadastro com senhas diferentes exibe erro de validação

- **Requisito relacionado:** RF03 - Cadastro de Usuário
- **Página:** `/cadastro`
- **Técnica de Modelagem:** Análise de Valor Limite
- **Responsável:** Arthur Silva

#### Passos Executados

```robot
*** Test Cases ***
Cadastro Com Senhas Diferentes Exibe Erro
    Open Browser    http://localhost:5173/cadastro    Chrome
    Input Text      id=name             Neymar Junior
    Input Text      id=cpf              65365293088
    Input Text      id=email            ney@email.com
    Input Text      id=password         abc123
    Input Text      id=confirmPassword  abc456
    Click Button    xpath=//button[@type='submit']
    Wait Until Element Is Visible    xpath=//*[contains(text(),'As senhas não coincidem')]
    Close Browser
```

- **Resultado esperado:** Mensagem "As senhas não coincidem" é visível; usuário permanece na página `/cadastro`.
- **Resultado obtido:** O comportamento ocorreu conforme esperado. Teste aprovado.