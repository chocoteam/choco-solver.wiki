Galak est une refonte du solveur de contraintes Choco.
Certains éléments y sont remaniés, alors que d'autres restent très proches de ce qu'ils pouvaient dans la version 2.1.3 de Choco.

# Le solveur

L'objet `Solver` est l'élement charnière.

On le construit de la manière suivante : 

`Solver solver = new Solver();` 

[Les variables](https://github.com/cprudhom/Galak/wiki/Les-variables), [les vues](https://github.com/cprudhom/Galak/wiki/Les-vues), [les contraintes](https://github.com/cprudhom/Galak/wiki/Les-contraintes), [les branchements](https://github.com/cprudhom/Galak/wiki/Les-branchements), [la propagation](https://github.com/cprudhom/Galak/wiki/La-propagation) et [la résolution](https://github.com/cprudhom/Galak/wiki/La-resolution)

# Resolution policies

### Satisfaction

The solver try to find a feasible solution through the command `solver.findSolution()` which returns:
* ESat.TRUE if a solution has been found.
* ESat.FALSE if the problem has no solution.
* ESat.UNDIFINED if the solver was neither able to find a solution, nor to prove unfeasibility, in the given amount of resource (time limit, fail limit...).

### Optimization

The solver try to find an optimal solution through the command `solver.findOptimalSolution(ResolutionPolicy, objectiveVariable)` which returns:
* ESat.TRUE if an optimal solution has been found and proved to be optimal.
* ESat.FALSE if the problem has no solution.
* ESat.UNDIFINED if the solver was neither able to find a solution, nor to prove unfeasibility/optimality, in the given amount of resource (time limit).

objectiveVariable is an `IntVar` representing an objective function while ResolutionPolicy is either `MINIMIZE`, either `MAXIMIZE`.

### Tuning the search

#### Restarts

#### LNS

[`en` Large Neighborhood Search](https://github.com/cprudhom/Galak/wiki/Large-Neighborhood-Search)
