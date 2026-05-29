# Modelo de Caso de Teste

## 1. Objetivo

Esta página define o modelo padrão utilizado pelo grupo para documentar os casos de teste do projeto **MedAgenda**.

O modelo será utilizado tanto para testes de aceite, relacionados aos requisitos do produto, quanto para testes de controle de falha, relacionados aos modos de falha identificados na FMEA.

Os casos de teste foram modelados utilizando técnicas de teste de caixa preta, com foco no comportamento externo do sistema.

## 2. Técnicas utilizadas

Os casos de teste do projeto utilizam as seguintes técnicas de teste de caixa preta:

| Técnica | Descrição |
|---|---|
| Partição de equivalência | Técnica que divide os dados de entrada em classes válidas e inválidas, reduzindo a quantidade de testes necessários sem perder cobertura relevante |
| Análise de valor de borda | Técnica que testa valores próximos aos limites mínimos e máximos aceitos pelo sistema |
| Tabela de decisão | Técnica usada quando o comportamento esperado depende da combinação de duas ou mais condições |

## 3. Template de caso de teste

Cada caso de teste deve seguir o modelo abaixo.

```text
# CT-XX-00 — Nome do caso de teste

## 1. Identificação

| Campo | Informação |
|---|---|
| ID do caso de teste | CT-XX-00 |
| Técnica utilizada | Partição de equivalência / Análise de valor de borda / Tabela de decisão |
| Tipo de teste | Teste de aceite / Teste de controle de falha |
| Requisito relacionado | R# |
| Modo de falha relacionado | F# |
| Teste relacionado na matriz | T# / TF# |
| Estado | Pendente / Em construção / Implementado / Aprovado / Reprovado |

## 2. Objetivo

Descrever o objetivo do caso de teste.

## 3. Pré-condições

Listar as condições necessárias antes da execução do teste.

## 4. Dados de teste

Informar os dados válidos, inválidos, valores de borda ou combinações utilizadas no teste.

## 5. Procedimento

1. Passo 1.
2. Passo 2.
3. Passo 3.

## 6. Resultado esperado

Descrever o comportamento esperado do sistema.

## 7. Critério de aprovação

O caso de teste será aprovado se o resultado obtido for igual ao resultado esperado.