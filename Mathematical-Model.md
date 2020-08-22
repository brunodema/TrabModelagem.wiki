# Mathematical Model
## Sets
* \Tau = {1,...,T} -> Set of time periods
* \D = {1,...,M} -> Set of depot nodes
* \C = {1,...,N} -> Set of customer nodes
## Parameters
* c_{ij} -> cost of assigning customer 'i' to depot node 'j' per time period
* c_{j} -> cost of using depot node 'j' per time period
* Max_D -> maximum number of depot nodes operating in a single time period
* Max_I -> maximum number of customer nodes that can be assigned to one home depot
## Variables
* D_{j}^{t} -> Binary variable equal to 1 if depot node 'j' is used during period 't'
* x_{ij}^{t} -> Binary variable equal to 1 if customer node 'i' is assigned to depot node 'j' during period 't'
## Objective Function
* Min Z = \sum_{t = 1}^{T} \sum_{j = 1}^{M} D_{j} * c_{j} \sum_{i = 1}^{N} x_{ij}^{t} * c_{ij}
## Subject to
* Number of active depot nodes LEQ to Max_D
* Number of assigned customers to a given depot LEQ to Max_I
* Each customer must be serviced exactly one time
* Customer can only be serviced by an active depot


