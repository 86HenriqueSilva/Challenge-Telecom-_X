# Análise de evasão, Telecom X (Parte 1)

Tratamento e análise da base de clientes de uma operadora, para entender quem cancela e onde agir. Projeto do programa Oracle Next Education (ONE), em parceria com a Alura. A empresa é fictícia.

A previsão com machine learning está na [Parte 2](https://github.com/86HenriqueSilva/Challenge-Telecon-x_2-).

## O que a análise mostra

- A evasão geral é de 25,7%, em 7.267 clientes.
- Clientes com contrato mês a mês são 89% de todos os que saíram.
- A fibra óptica gera R$ 292 mil por mês e concentra parte importante do risco.
- Cheque eletrônico é a forma de pagamento com maior evasão: 43,8%.

## Como foi feito

1. **Extração** da base em JSON e transformação em tabela
2. **Tratamento**: tradução, tipos e valores padronizados
3. **Clientes sem status**: 224 registros tratados como ativos, porque o perfil deles se parece mais com o de quem ficou
4. **Análise** de receita, serviços e perfil
5. **Pontuação de risco** por regra simples e lista de 1.628 clientes para contato
6. **Simulação** de 10 anos, com e sem ações de retenção

## Limites

- Tratar os 224 clientes como ativos é uma premissa. O ideal seria confirmar com a operadora.
- A simulação supõe que as ações reduzam a evasão de 25,7% para 15,8%. É uma hipótese para dimensionar o ganho possível, não um resultado medido.

**Tecnologias:** Python, Pandas, NumPy, Seaborn, Matplotlib, OpenCV

## Como executar

Abra `Challenge_Telecom_X.ipynb` no Google Colab e execute as células em ordem. Elas geram os arquivos usados nas etapas seguintes.

## Autor

Henrique Silva | [LinkedIn](https://www.linkedin.com/in/henriquesilvatech/)
