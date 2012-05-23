Large Neighborhood Search (LNS) is a meta-heuristic which consists in iteratively fixing some variables and solving the associated subproblem. 

### Distributed LNS

### Sequential LNS

## Basics

Setting up a LNS is very easy in Galak. It basically consists in a few steps:
1 - Create a `Solver` and encode the model for a complete search
2 - Plug a `SearchMonitor` that extends `Abstract_LNS_Monitor` to the solver
3 - Implement abstract methods of the monitor
4 - Execute your program

The only difficult part is step 3 where you must decide how to run your LNS:
- When should I trigger the LNS? When to reset the search?
- How many and which variables should I fix? 
