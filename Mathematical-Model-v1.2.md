# Mathematical Model
## Sets
* \Tau = {1,...,T} -> Set of time periods
* D = {1,...,M} -> Set of depot nodes
* C = {1,...,N} -> Set of customer nodes
* \Gamma = {1,...,G} -> Set of priority groups
## Parameters
* c_{ij} -> cost of assigning customer 'i' to depot node 'j'
* c_{j} -> cost of using depot node 'j'
* Max_D -> maximum number of depot nodes operating per period
* Max_I -> maximum number of customer nodes that can be assigned to one depot per period
## Variables
* y_{j}^{t} -> Binary variable equal to 1 if depot node 'j' is used during period 't'
* x_{ijg}^{t} -> Binary variable equal to 1 if customer node 'i' from priority group 'g' is assigned to depot node 'j' during period 't'
* P_{g}^{t} -> Binary variable equal to 1 if all customers from priority group 'g' were already serviced by period 't'
## Objective Function
* Min Z = \sum_{t = 1}^{T} \sum_{j = 1}^{M} y_{j} * c_{j} \sum_{i = 1}^{N} \sum_{g = 1}^{G} x_{ijg}^{t} * c_{ij}
## Subject to
1 - Number of active depot nodes LEQ to Max_D\
2 - Each customer must be serviced exactly one time\
3(a) - Number of assigned customers to a given depot LEQ to Max_I\
3(b) - A Customer can only be serviced by an active depot
4(a) - Precedence variables equal to one if customers from group are serviced by period 't'
4(b) - Relationship between precedence variables and customer assignment to depot ones


