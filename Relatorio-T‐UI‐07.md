# Relatório de Execução de Teste de Interface — Painel Admin: Listar Usuários

## Teste

**T-UI-07 — Admin visualiza lista de usuários**

## Responsável

Enrico Tulio

## Interface testada

```text
/login
/admin
/admin/usuarios
```

## Ferramentas utilizadas

| Item | Valor |
|---|---|
| Ferramenta | Robot Framework |
| Biblioteca | SeleniumLibrary |
| Navegador | Google Chrome |
| Ambiente | Localhost |
| URL inicial | `http://localhost:5173/login` |
| Arquivo de teste | `testes_enrico.robot` |

## Comando de execução

```bash
robot testes_enrico.robot
```

## Caso de teste e evidência

### CT-UI-07 — Admin visualiza lista de usuários

## Passos executados

```robot
Admin Visualiza Lista De Usuarios
    Open Browser    http://localhost:5173/login    Chrome
    Input Text      id=cpf        00000000000
    Input Text      id=password   111111
    Click Button    xpath=//button[@type='submit']
    Wait Until Location Is    http://localhost:5173/admin    10s
    Wait Until Element Is Visible    xpath=//h3[text()='Gerenciar Usuários']    10s
    Click Element    xpath=//h3[text()='Gerenciar Usuários']/ancestor::div[contains(@class, 'cursor-pointer')][1]
    Wait Until Page Contains    Gestão de Usuários    10s
    Close Browser
```

## Resultado esperado

```text
A página /admin/usuarios deve carregar e exibir a tela Gestão de Usuários.
```

## Resultado obtido

```text
O sistema realizou login com o usuário administrador, carregou o painel administrativo, exibiu a opção Gerenciar Usuários e, após o clique, apresentou a tela Gestão de Usuários.
```

## Status

```text
Aprovado
```

## Evidências da execução

Os arquivos abaixo foram gerados pelo Robot Framework durante a execução da suíte de testes:

| Arquivo | Descrição |
|---|---|
| `report.html` | Resumo executivo da execução dos testes |
| `log.html` | Log detalhado da execução dos testes |
| `output.xml` | Resultado bruto estruturado da execução |

## Links dos artefatos no repositório

Substitua os caminhos abaixo pelos links reais após subir os arquivos no GitHub:

```text
report.html:
https://github.com/enricotulio11/Projeto-Teste-de-Software/blob/main/testes/Enrico_Tulio/report.html

log.html:
https://github.com/enricotulio11/Projeto-Teste-de-Software/blob/main/testes/Enrico_Tulio/log.html

output.xml:
https://github.com/enricotulio11/Projeto-Teste-de-Software/blob/main/testes/Enrico_Tulio/output.xml
```

## Resumo dos resultados

| Total de testes executados nesta página | Aprovados | Reprovados |
|---|---|---|
| 1 | 1 | 0 |

## Conclusão

O teste automatizado validou corretamente o acesso do administrador à funcionalidade de gerenciamento de usuários. O comportamento obtido foi compatível com o resultado esperado, pois a tela **Gestão de Usuários** foi exibida após o login e a navegação pelo painel administrativo.