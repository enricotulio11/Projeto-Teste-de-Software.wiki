# CT-VB-04 — Validação do tamanho do nome do dependente

## 1. Identificação

| Campo | Informação |
|---|---|
| ID do caso de teste | CT-VB-04 |
| Técnica utilizada | Análise de valor de borda |
| Tipo de teste | Teste de aceite e teste de controle de falha |
| Requisito relacionado | R1 |
| Modo de falha relacionado | F2 |
| Teste relacionado na matriz | T1, T2, T3, TF2 |
| Estado | P |

## 2. Objetivo

Verificar se o sistema valida corretamente o tamanho do nome do dependente.

## 3. Pré-condições

- Responsável autenticado.
- Tela de cadastro de dependente disponível.
- Tamanho mínimo adotado: 2 caracteres.

## 4. Dados de teste

| Valor | Descrição | Resultado esperado |
|---|---|---|
| 0 caracteres | Campo vazio | Bloqueado |
| 1 caractere | Abaixo do limite | Bloqueado |
| 2 caracteres | Limite válido | Aceito |
| 3 caracteres | Acima do limite | Aceito |

## 5. Procedimento

1. Acessar cadastro de dependente.
2. Informar nomes com tamanhos diferentes.
3. Preencher CPF válido.
4. Tentar salvar.

## 6. Resultado esperado

O sistema deve aceitar apenas nomes com tamanho igual ou superior ao mínimo definido.

## 7. Critério de aprovação

O teste será aprovado se os valores abaixo do limite forem bloqueados.