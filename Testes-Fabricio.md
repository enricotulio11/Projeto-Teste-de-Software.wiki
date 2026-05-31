# Relatório de Testes de UI - Fabricio

## Resumo da Execução

| Total de Testes | Aprovados | Reprovados |
|:---:|:---:|:---:|
| 2 | 2 | 0 |

## Evidência de Execução
- **Arquivo de Execução (Scripts):** `testes_fabricio.robot`
- **Artefatos Gerados:**
  - `[log.html](https://github.com/enricotulio11/Projeto-Teste-de-Software/blob/main/testes/Fabricio_Lucas/log.html)` (Logs detalhados da execução)
  - `[report.html](https://github.com/enricotulio11/Projeto-Teste-de-Software/blob/main/testes/Fabricio_Lucas/report.html)` (Relatório de alto nível)
  - `[output.xml](https://github.com/enricotulio11/Projeto-Teste-de-Software/blob/main/testes/Fabricio_Lucas/output.xml)` (Dados estruturados da execução)

---

## Tabela de Evidência de Casos de Teste

| ID do Teste | Descrição do Caso de Teste | Página | Técnica de Modelagem | Resultado Esperado | Status |
|---|---|---|---|---|---|
| **T-UI-01** | Login com credenciais válidas redireciona ao dashboard | `/login` | Partição de Equivalência | Redirecionamento para `/dashboard` | ✅ Aprovado |
| **T-UI-02** | Login com senha incorreta exibe mensagem de erro | `/login` | Partição de Equivalência | Mensagem "CPF ou senha incorretos" visível | ✅ Aprovado |

---

## Detalhamento dos Casos de Teste

### T-UI-01 — Login com credenciais válidas redireciona ao dashboard
- **Página:** `/login`
- **Técnica de Modelagem:** Partição de Equivalência
- **Responsável:** Fabricio
- **Pré-condição:** Usuário comum já cadastrado no sistema.

#### Passos Executados
```robot
*** Test Cases ***
Login Valido Redireciona Para Dashboard
    Open Browser    http://localhost:5173/login    Chrome
    Input Text      id=cpf        12345678901
    Input Text      id=password   123456
    Click Button    xpath=//button[@type='submit']
    Wait Until Location Is    http://localhost:5173/dashboard
    Close Browser
```

- **Resultado esperado:** Redirecionamento para `/dashboard` e exibição do nome do usuário no header.
- **Resultado obtido:** O comportamento ocorreu conforme esperado. Teste aprovado.

---

### T-UI-02 — Login com senha incorreta exibe mensagem de erro
- **Página:** `/login`
- **Técnica de Modelagem:** Partição de Equivalência
- **Responsável:** Fabricio

#### Passos Executados
```robot
*** Test Cases ***
Login Invalido Exibe Mensagem De Erro
    Open Browser    http://localhost:5173/login    Chrome
    Input Text      id=cpf        12345678901
    Input Text      id=password   senhaerrada
    Click Button    xpath=//button[@type='submit']
    Wait Until Element Is Visible    xpath=//*[contains(text(),'CPF ou senha incorretos')]
    Close Browser
```

- **Resultado esperado:** Mensagem "CPF ou senha incorretos" visível na página.
- **Resultado obtido:** O comportamento ocorreu conforme esperado. Teste aprovado.
