# CT-VB-03 — Validação do tamanho da senha

## 1. Identificação

| Campo | Informação |
|---|---|
| ID do caso de teste | CT-VB-03 |
| Técnica utilizada | Análise de valor de borda |
| Tipo de teste | Teste de controle de falha |
| Requisito relacionado | R2 |
| Modo de falha relacionado | F11 |
| Teste relacionado na matriz | TF11 |
| Estado | P |

## 2. Objetivo

Verificar se o sistema respeita o tamanho mínimo da senha.

## 3. Pré-condições

- Tela de cadastro disponível.
- Tamanho mínimo adotado para senha: 8 caracteres.

## 4. Dados de teste

| Valor | Descrição | Resultado esperado |
|---|---|---|
| 7 caracteres | Abaixo do limite | Bloqueado |
| 8 caracteres | Limite válido | Aceito |
| 9 caracteres | Acima do limite | Aceito |

## 5. Procedimento

1. Acessar tela de cadastro.
2. Informar senhas com 7, 8 e 9 caracteres.
3. Confirmar a senha corretamente.
4. Tentar finalizar o cadastro.

## 6. Resultado esperado

O sistema deve bloquear senha abaixo do mínimo e aceitar senha no limite ou acima.

## 7. Critério de aprovação

O teste será aprovado se o limite mínimo for respeitado.