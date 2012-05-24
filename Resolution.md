# Resolution policies

### Satisfaction

The solver try to find a feasible solution through the command `solver.findSolution()` which returns:
* ESat.TRUE if a solution has been found.
* ESat.FALSE if the problem has no solution.
* ESat.UNDIFINED if the solver was neither able to find a solution, nor to prove unfeasibility, within the allocated resource (time limit).

### Optimization

The solver try to find an optimal solution through the command `solver.findOptimalSolution(ResolutionPolicy, objectiveVariable)` which returns:
* ESat.TRUE if an optimal solution has been found and proved to be optimal.
* ESat.FALSE if the problem has no solution.
* ESat.UNDIFINED if the solver was neither able to find a solution, nor to prove unfeasibility/optimality, within the allocated resource.

objectiveVariable is an `IntVar` representing an objective function while ResolutionPolicy is either `MINIMIZE`, either `MAXIMIZE`.

### Tuning the search

#### Restarts

The search is sometimes trapped into a subtree of the tree search because of a bad decision that has been performed too early in the tree search to be brought into question. 
If so, the search can be improved by using restarts. Restarts can be triggered by a `SearchMonitor` or whenever a solution has been found with the command `solver.getSearchLoop().restartAfterEachSolution(true);`.

#### Meta-heuristics

Galak is well suited to use a [Large Neighborhood Search](https://github.com/cprudhom/Galak/wiki/Large-Neighborhood-Search). Which is a generic and powerful meta-heuristic.
