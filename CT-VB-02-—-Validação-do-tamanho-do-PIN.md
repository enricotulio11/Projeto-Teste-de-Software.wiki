# CT-VB-02 — Validação do tamanho do PIN

## 1. Identificação

| Campo | Informação |
|---|---|
| ID do caso de teste | CT-VB-02 |
| Técnica utilizada | Análise de valor de borda |
| Tipo de teste | Teste de controle de falha |
| Requisito relacionado | R2 |
| Modo de falha relacionado | F12 |
| Teste relacionado na matriz | TF12 |
| Estado | P |

## 2. Objetivo

Verificar se o sistema aceita apenas PIN com tamanho válido.

## 3. Pré-condições

- Tela de cadastro ou login disponível.
- Tamanho adotado para o PIN: 4 dígitos.

## 4. Dados de teste

| Valor | Descrição | Resultado esperado |
|---|---|---|
| 3 dígitos | Abaixo do limite | Bloqueado |
| 4 dígitos | Limite válido | Aceito |
| 5 dígitos | Acima do limite | Bloqueado |

## 5. Procedimento

1. Acessar tela que solicita PIN.
2. Inserir PIN com 3, 4 e 5 dígitos.
3. Tentar concluir a ação.
4. Observar o comportamento.

## 6. Resultado esperado

Somente PIN com 4 dígitos deve ser aceito.

## 7. Critério de aprovação

O teste será aprovado se os valores de borda inválidos forem bloqueados.