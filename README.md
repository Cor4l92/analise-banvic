# Análise de dados do BanVic

Desafio de Engenharia de Analytics: analisar as transações de um banco fictício, o Banco Vitória (BanVic), e mostrar o que os dados ajudam a decidir.

![Painel com transações por tipo, por dia da semana, por agência e por mês](docs/painel.png)

## O que a análise encontrou

| Pergunta | Resposta |
| --- | --- |
| Qual agência tem mais transações? | A Digital, com 33.167. É quase quatro vezes a segunda colocada, a Matriz (8.610) |
| E menos? | Recife, com 374 |
| Em que dia há mais transações? | Quinta-feira, com 21.016 |
| Em que dia o valor médio é maior? | Domingo, com R$ 481,06 |
| Meses pares têm valor médio maior? | Não. Ímpares: R$ 516,17. Pares: R$ 276,76 |

**Cuidado ao ler:** o gráfico mensal tem um pico isolado no fim da série, que pode puxar a média dos meses ímpares. Antes de decidir algo com esse número, vale investigar esse mês.

## Como foi feito

1. Leitura de 7 tabelas em CSV com Pandas.
2. Conversão das datas e remoção das inválidas.
3. Criação de colunas de dia da semana, mês, ano e mês par.
4. Retirada dos estornos de débito das médias.
5. União de transações, contas e agências.
6. Painel com Matplotlib e Seaborn.

## Ver a análise

O arquivo `.html` deste repositório é o notebook completo, com código e resultados. Baixe e abra no navegador. Os dados do desafio não estão aqui, então o código serve para leitura.

**Tecnologias:** Python, Pandas, Matplotlib, Seaborn e Jupyter.
