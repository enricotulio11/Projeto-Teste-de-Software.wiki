# Relatório de Execução de Teste de Interface — Logout Redireciona para Login

## Teste

**T-UI-08 — Logout redireciona para tela de login**

## Responsável

Enrico Tulio

## Interface testada

```text
/login
/dashboard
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

### CT-UI-08 — Logout redireciona para login

## Passos executados

```robot
Logout Redireciona Para Login
    Open Browser    http://localhost:5173/login    Chrome
    Input Text      id=cpf        12345678901
    Input Text      id=password   123456
    Click Button    xpath=//button[@type='submit']
    Wait Until Location Is    http://localhost:5173/dashboard
    Click Button    xpath=//button[contains(.,'Sair')]
    Wait Until Location Is    http://localhost:5173/login
    Close Browser
```

## Resultado esperado

```text
Após clicar em Sair, o usuário deve ser redirecionado para a tela de login.
```

## Resultado obtido

```text
O sistema realizou login com o usuário comum, acessou o dashboard, executou a ação de logout e redirecionou corretamente para a URL http://localhost:5173/login.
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

O teste automatizado validou corretamente o comportamento de logout. Após o clique no botão **Sair**, o sistema redirecionou o usuário para a tela de login, conforme o resultado esperado.