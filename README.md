# Análise de clientes de cartão de crédito

Análise em Excel de 10.127 clientes de um banco: retrato da base, tipos de cartão, limite de crédito e inadimplência. Este é o meu primeiro projeto de análise de dados.

O projeto foi feito seguindo o curso **Análise de Dados**, da Data Class Academy (instrutor André Krul): as perguntas, a organização das abas, as faixas e a sequência das análises vêm das aulas. Os textos e a apresentação são próprios.

## Pergunta principal

Onde estão as oportunidades e os riscos na carteira de cartões do banco?

## Principais resultados

**1. Retrato da base**
- 656.824 transações somam R$ 44,6 milhões em 12 meses.
- Na mediana, cada cliente fez 67 transações e gastou R$ 3,9 mil.

**2. Tipos de cartão**
- O cartão Blue tem 93% dos clientes e 89% do valor transacionado.
- 109 clientes Blue têm gasto e limite iguais ou acima das medianas do Silver. São candidatos a upgrade.

**3. Limite de crédito**
- 66% dos clientes com limite acima de R$ 20 mil gastam até R$ 5 mil por ano.
- 511 clientes têm limite perto de R$ 35 mil, e 58% deles gastam menos de R$ 5 mil por ano.

**4. Inadimplência**
- A taxa geral é de 16% (1.627 clientes).
- A maior taxa por escolaridade é a de doutorado, com 19%.
- Combinando as variáveis, o maior risco está em doutores com salário menor que $ 40 mil: 23%.

## Como a planilha está organizada

| Aba | Conteúdo |
|---|---|
| BASE DE DADOS | Base tratada, com as faixas de idade, limite e gasto |
| PROBLEM & SOLVING | Perguntas que guiaram o projeto, com as respostas |
| GRAFICO | Dados separados por cartão, usados no gráfico de dispersão |
| GERAL | Overview e quebras por gênero, idade, salário e escolaridade |
| TIPOS DE CARTOES | Distribuição, média ou mediana e comportamento de cada cartão |
| LIMITE DE CREDITO | Faixas de limite, limite x gasto e histogramas |
| INADIMPLENCIA | Taxas por salário, escolaridade e idade, e a combinação das variáveis |
| AUX | Fonte e tratamento dos dados |

No curso, as quebras são feitas com Tabela Dinâmica. Aqui elas usam CONT.SES e SOMASES.

## Cuidados com os dados

- Nos registros conferidos, a base coincide com a *Credit Card Customers* (BankChurners), em que o campo equivalente a `default` marca clientes que **cancelaram** o cartão. O termo "inadimplência" vem da versão em português.
- Os resultados mostram associação, não causa.
- Platinum tem só 20 clientes, e doutorado com salário acima de $ 120 mil tem 67. As taxas de grupos pequenos variam muito.
- A base usa $ no salário e não informa a moeda dos valores. R$ segue a convenção do curso.

## Arquivos

- `analise-cartao-de-credito.xlsx`: planilha com a análise completa
- `apresentacao.pdf`: apresentação dos resultados
- `credito.csv`: base original

## Fonte

[Limite de Crédito Bancário](https://www.kaggle.com/datasets/srgiolutzer/limite-de-crdito-bancrio), no Kaggle.

## Autor

Pedro da Luz, estudante de Engenharia da Computação e entusiasta de dados.
