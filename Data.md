## Population:
|Info|Source|
|----|---|
|1.948.626|IBGE, 2020*|

\* Estimated population
## Medical Centers
|Info|Source|
|----|---|
|127|Google Maps query -> 'postos de saúde Curitiba', 2020|
|114|http://www.saude.curitiba.pr.gov.br/images/a_secretaria/imagens/Areas-de-abrangencia-2020.pdf, 2020|

## Endangered population (%)
|Info|Source|
|----|---|
|37,7%|https://www.metropoles.com/saude/grupo-de-risco-da-covid-19-no-brasil-e-de-80-milhoes-afirma-pesquisa*, 2020|
|22%|https://super.abril.com.br/saude/22-da-populacao-mundial-pode-desenvolver-quadros-graves-de-covid-19/**, 2020|
|50%|https://saude.abril.com.br/medicina/coronavirus-mais-da-metade-dos-brasileiros-esta-em-algum-grupo-de-risco/***, 2020|

\* Assuming 80.000.000 divided by the estimated population of Brazil 211.990.350 (IBGE, 2020)\
\** Percentage considering global population\
\*** Average value from data presented in the report

* Average medical centers: 120,5
* Average endangered population percentage: 36,6%
* Average endangered population: 1.948.626 * 36,6% = 713.197,1
* Endangered persons per medical centers: 713.197,1/120,5 = 5.918,6

## Sample instance
Settings:
* time_periods = 2
* max_depot_nodes_per_period = 20
* max_nodes_per_depot = 3.000
* depot_usage_cost = 1000,00
* n_depots = 15
* n_nodes = 60.000
* x_dim = 1.000
* y_dim = 1.000
* depot_creation_radius = 100
* RNG seed = 1.000

Instance:\
![](https://i.ibb.co/ZHwSd8L/instance.png)\
Solution:\
![](https://i.ibb.co/pKM7MWd/solution-0.png)\
![](https://i.ibb.co/n8hMpKR/solution-1.png)