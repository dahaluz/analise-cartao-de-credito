# Análise de clientes de cartão de crédito

Análise em Excel de 10.127 clientes de um banco: perfil, tipos de cartão, limites de crédito e inadimplência. Este é o meu primeiro projeto de análise de dados.

O projeto segue o tema do curso **Análise de Dados**, da Data Class Academy. As análises, os textos e as recomendações são próprios.

## Principais resultados

- **O limite segue o salário, o gasto não.** O limite médio vai de $ 3.755 a $ 19.718 entre a menor e a maior faixa de salário. O gasto anual vai só de $ 4.364 a $ 4.530.
- **O crédito está concentrado.** 12,5% dos clientes têm limite acima de 20 mil. Eles somam 42,5% de todo o limite e 15,7% do gasto.
- **Há limite parado.** 1.612 clientes gastam no ano menos de 20% do próprio limite e guardam 39% do crédito.
- **O uso do cartão é o sinal mais forte.** A taxa de inadimplência é de 34,4% entre quem fez até 60 transações no ano e de 3,9% entre os demais. Por faixa de salário, ela varia pouco: de 13,5% a 17,3%.

## Cuidados com os dados

- Nos registros conferidos, a base coincide com a *Credit Card Customers* (BankChurners), em que o campo equivalente a `default` marca clientes que **cancelaram** o cartão. O termo "inadimplência" vem da versão em português.
- Os resultados mostram associação, não causa. Pouco uso pode ser consequência da saída do cliente.
- Platinum tem só 20 clientes, pouco para conclusões.
- 1.112 clientes não informaram salário e 1.519 não informaram escolaridade.

## Arquivos

| Arquivo | Conteúdo |
|---|---|
| `analise-cartao-de-credito.xlsx` | Resumo, quatro abas de análise com fórmulas e gráficos, e a base tratada |
| `apresentacao.pdf` | Apresentação de 9 slides com os achados e as recomendações |
| `credito.csv` | Base original |

Nas abas 3 e 4, as células amarelas mudam os critérios e recalculam os resultados.

## Fonte

[Limite de Crédito Bancário](https://www.kaggle.com/datasets/srgiolutzer/limite-de-crdito-bancrio), no Kaggle.

## Autor

Pedro da Luz, estudante de Engenharia da Computação e entusiasta de dados.
