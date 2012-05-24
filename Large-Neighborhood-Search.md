Large Neighborhood Search (LNS) is a meta-heuristic which consists in iteratively fixing some variables (and relaxing others) and solving the associated subproblem. 

# Distributed LNS

### Decomposed LNS
In some problems (e.g. the TSP) a solution can be split into disjoint subproblems (called slaves). This enables to solve them simultaneously using the distributed framework `Abstract_Parallel_Master / Abstract_Parallel_Slave`: 

1) The master finds a solution, 

2) create `n` slaves

3) Set the input data of the slaves

4) Each slave use a new Thread to create a model and solve its subproblem (since they are disjoints, parallelism does not bring much synchronization issues) and informs the master when it has finished

5) When all slaves did their job, the master aggregates slaves' solution to get a new (at least better) solution that is now the current best solution

6) Update the decomposition policy and go to step 3)

Notice that in such a configuration, slaves do not communicate each other

### Not Decomposed LNS

If distributed subproblems do not form a decomposition of the initial problem, i.e. slaves cannot be aggregated, then the previous framework can be used if step 5 is turned into:

5) When all slaves did their job, the master gets the best solution and set it as the current best solution

Moreover, slaves can now communicate their objective value :

1) When a slave find a better solution, it tells the new objective value to the master 

2) The master posts a cut to all slaves.

WARNING : this has not been tested yet but should work in theory ^^

# Sequential LNS

Setting up a LNS is very easy in Galak. It basically consists in a few steps:

1) Create a `Solver` and encode the model for a complete search

2) Plug a `SearchMonitor` that extends `Abstract_LNS_Monitor` to the solver

3) Implement abstract methods of the monitor

4) Execute your program

The only difficult part is step 3 where you must answer some conception questions:

- When should I trigger the LNS? (Since the first solution? Or maybe I should try to improve it a little bit?)

- When to reset the search? (Every time a new solution is found? Every 100 fails? When the tree search is closed?...)

- How many and which variables should I fix? (Random selection? Structural selection ? Cost based selection?...)

- How should I update policy? (VLNS: Should I decrease the amount of fixed variables during search? ALNS: Should I use some kind of pheromones to decide how I should fix variables?)

All those questions are problem/instance dependent and thus should be answered by the user.
However, some default configuration will be provided.

### Basic behavior

The Abstract_LNS_Monitor starts at the soonest when a solution has been found. Thus if the problem is not feasible, the model can prove it. Then, the LNS can start in order to converge fast to good solutions. When it gets trapped into a local optimum, it can decrease the amount of fixed variables, until 0 which enables an optimality proof. This behavior is well suited when the initial objective bounds are far from the optimal value and when the cost based filtering is powerful => LNS enables to get good bounds quickly in order to prove optimality efficiently.