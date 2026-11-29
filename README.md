## Descrição do projeto

Este projeto apresenta uma análise exploratória de dados de acidentes de trânsito utilizando Python. O objetivo é identificar padrões nas ocorrências, analisar a quantidade de vítimas por tipo de acidente e comparar estatisticamente os acidentes ocorridos em dias úteis e nos fins de semana.

A base utilizada contém 300 registros e 16 variáveis. Os dados são sintéticos e foram criados exclusivamente para fins educacionais, não representando acidentes reais de uma cidade ou região.

## Integrante

- Gabriel de Alencar Araújo

## Ferramentas utilizadas

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Excel

## Estrutura do projeto

- dados/base_acidentes_transito_300_registros.xlsx`: base original utilizada na análise.
- analise_acidentes_transito.ipynb`: notebook com os códigos, gráficos, resultados e conclusões.
- README.md`: apresentação e documentação resumida do projeto.

## Perguntas investigadas

1. Em quais dias da semana ocorrem mais acidentes?
2. Quais tipos de acidente apresentam maior número médio de vítimas?
3. Existe diferença significativa na média de vítimas entre acidentes ocorridos em dias úteis e nos fins de semana?

## Preparação dos dados

Foram realizadas as seguintes verificações:

- quantidade de linhas e colunas;
- tipos das variáveis;
- presença de valores ausentes;
- existência de registros duplicados;
- estatística descritiva das variáveis numéricas.

A base possui 300 registros e 16 colunas. Não foram identificados valores ausentes nem registros duplicados, portanto não foi necessário excluir ou preencher registros.

## Principais resultados

O sábado apresentou a maior quantidade de acidentes entre os dias analisados. A segunda-feira também apresentou um número elevado de ocorrências, enquanto a quinta-feira registrou a menor quantidade.

Na análise por tipo de acidente, os atropelamentos apresentaram o maior número médio de vítimas. Os capotamentos também apresentaram média elevada, enquanto as colisões traseiras registraram a menor média.

Na comparação entre períodos da semana, foram encontrados:

- 201 acidentes em dias úteis;
- 99 acidentes nos fins de semana;
- média de 1,39 vítima por acidente em dias úteis;
- média de 1,83 vítima por acidente nos fins de semana.

## Teste de hipótese

Foi utilizado o teste t de Welch para comparar a média de vítimas entre acidentes ocorridos em dias úteis e nos fins de semana.

As hipóteses foram definidas da seguinte forma:

- H₀: a média de vítimas em dias úteis é igual à média de vítimas nos fins de semana.
- H₁: a média de vítimas em dias úteis é diferente da média de vítimas nos fins de semana.

Foi considerado um nível de significância de 5%.

O teste apresentou:

- estatística t de -3,7651;
- valor-p de 0,0002.

Como o valor-p foi inferior a 0,05, a hipótese nula foi rejeitada. Dessa forma, existe evidência estatística de diferença entre as médias dos grupos. Na base analisada, os acidentes ocorridos nos fins de semana apresentaram maior número médio de vítimas.

## Limitações

A base utilizada é sintética e foi criada para fins educacionais. Portanto, os resultados não representam necessariamente o comportamento dos acidentes de trânsito de uma cidade ou região real.

A análise identifica associações entre as variáveis, mas não estabelece relações de causa e efeito. Outros fatores, como horário, tipo de acidente, condições climáticas e condições da via, também podem influenciar a quantidade de vítimas.

## Como executar o projeto

1. Faça o download do repositório ou da pasta do projeto.
2. Abra o arquivo `analise_acidentes_transito.ipynb` no Google Colab ou no Jupyter Notebook.
3. Mantenha a base dentro da pasta `dados`.
4. Execute as células do notebook na ordem apresentada.
5. Para validar a execução completa, utilize a opção **Reiniciar e executar tudo**.

## Reflexão sobre o uso de Python

O uso de Python facilitou a análise porque permitiu executar filtros, agrupamentos, cálculos estatísticos e visualizações de maneira organizada e reproduzível. Comparado a uma planilha, o código torna mais fácil repetir as mesmas etapas quando a base é atualizada, além de registrar todas as transformações realizadas durante a análise.
