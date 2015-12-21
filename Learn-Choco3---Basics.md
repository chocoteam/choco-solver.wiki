This document is related to [Choco3](www.choco-solver.org) a Java library for Constraint Programming (CP).
This is document is a tutorial, it is designed to be step-by-step instructions specifically created to walk a beginner through particular tasks from beginning to end. It aims at avoid common pitfalls and to highlight key concepts. 

***
**This tutorial is not about Constraint Programming.**
However, some aspects of the paradigm are presented here to clarify some points.
***

**Table of Contents**

- [Solver](#solver) 
- [Variables](#variables)
- [Constraints](#constraints)
- [Strategies](#strategies)
- [Resolution](#resolution)
- [Sums up it all](#sumup)

# <a name=solver></a>`Solver`

The `Solver` is the header component in Constraint Programming libraries.
In Choco3, it stores the variables and constraints which define the problem to solve with but also drives the resolution.

An instance of `Solver` is created with:

```java 
Solver aSolver = new Solver("My solver");
```

Giving a name to a `Solver` is optional. If a solver is not named, a default one will be generated automatically.
In the `Solver`'s constructor, internal structures are initialized with default values, most of them can be modified later on. 


# <a name=variables></a> Variables

A variable is the *unknown* of a problem.
Each variable is created with an initial domain, explicitly describing the values this variable can be assigned to.
There are four types of variables in Choco3: *integer variable*, *boolean variable*, *set variable* and *real variable*.

### Integer variable (`IntVar`)

An integer variable declares a domain only composed of `int`s.
Such a variable is said to be instantiated when its domain is reduced to a single value.

Here is the code to declare a variable named "x1" which can take its value between 1 and 5.
```java
// x1 can take its value in [1,5]
IntVar x1 = VariableFactory.bounded("x1", 1, 5, aSolver);
```

The first argument is the name of the variable, the second is the domain's lower bound (`1`), the third is the domain's upper bound (`5`) and the last one is the declaring solver. 
A variable can only be declared in a single solver.

To declare a variable, the `VariableFactory` (or short-named `VF`) is required, it provides many ways to declare integer variable:

```java
// x2 can take its value in {2,4,5,7}
IntVar x2 = VF.enumerated("x2", new int[]{2,4,5,7}, aSolver);
// x3 is a constant with only one value in its domain
IntVar x3 = VF.fixed("x2", 8, aSolver);
```

***
**Bounded or enumerated?**
Most of the time, declaring a *bounded* domain variable is recommended when the domain is very large. 
Indeed, an *enumerated* domain will store all values, whereas *bounded* one will only store the two bounds.
However, there is no way to make holes in the domain of a *bounded* variable.

This should be kept in mind when declaring integer variables.
***

The `VariableFactory` provides also methods to declare arrays or matrices of integer variables.

### Boolean variable (`BoolVar`)

An boolean variable is a specific integer variable whom domain is only composed of two values: `0` and `1`.
When dealing with logical constraint, `0` is `false` and `1` is `true`. 

Here is the code to declare a boolean variable named "b1".
```java
// b1 is a boolean variable
BoolVar x1 = VF.bool("b1", aSolver);
```

The first argument is the name of the variable and the last one is the declaring solver. 

### Set variable (`SetVar`)

An set variable declares a domain only composed of `int`s.
A set variable is composed of two sets: 
- the *kernel* set which defines the values that **must** belong the instantiated set,
- the *envelope* set which defines the values that **can** belong the instantiated set.

Such a variable can be instantiated to a (possibly empty) set of values when the two sets are equal.

Here is the code to declare a set variable named "s1". 
```java
SetVar s1 = VF.set("s1", new int[]{1,2,3,4,5}, new int[]{1,2}, aSolver);
```

The first argument is the name of the variable, the second is the initial envelope set, the third is the initial kernel set and the last one is the declaring solver.

### Real variable (`RealVar`)

An set variable declares a domain only composed of `double`s.
Using such variable in Choco3 requires to install [Ibex](http://www.ibex-lib.org), a C++ library for constraint processing over real numbers. 

# <a name=constraints></a> Constraints

A constraint is a relation between one or more variables of the problem.
It defines how its variables should be for the constraint to hold.
All of the constraints posted in a solver must be satisfied.
So then, a *solution* is found.
A solution is a complete assignment of the variables to value of their domain in such way that all constraints are satisfied.

**Note that** the complete assignment condition is necessary.

## Principles 

### Filtering forbidden values

A constraint is equipped with a set of *propagators*, filtering algorithms, which remove from the constraint's variables values that cannot satisfy the constraint.

Consider three variables `x1=[1,4]` and `x2=[1,4]` linked together with a "strictly less" constraint : `x1 < x2`.
The constraint is satisfied if `x1` is instantiated to a value strictly less than the one assigned to `x2`.
Then, a simple deduction allows to remove `4` from `x1`.
Indeed, if `x1` is instantiated to `3`, then there is no value left in the domain of `x2` to satisfy the constraint. In addition, `1` can be removed from `x2`.

### Propagation

When all forbidden values are removed from variables with respect to a constraint, other constraints involving the modified variables should be aware of that modification because they may filter more values too.
This is called *propagation* and this is managed by the `Solver`.

Consider now the previous example with an additional variable `x3=[1,4]` and an additional "strictly less" constraint : `x2 < x3`. After having updated `x1` and `x2` wrt to `x1 < x2`, the filtering algorithm of `x2 < x3` is applied. It removes `1` from `x2` and `3,4` from `x3`. 
Then `x1 < x2` is informed of `x2` lower bound modification and it removes `3` from `x1`.
`x2 < x3` cannot remove more values, a *fix point* is reached: no more deductions can be done wrt the constraints and the current state of variables. 

The domains are thus: `x1=[1,2]`, `x3=[2,3]`, `x3=[3,4]`. 

Even though this example is very simple, it exemplifies how variables are linked together through the constraint network. 


## Constraint factories

There exists various constraints, each of them comes with a specific semantic and/or deduction strength.
Selecting the right combinations of constraints, together with the right domain representation, to express a model is a very important step which prepares the resolution.

As variables can be declared thanks to the `VariableFactory`, there exists factories to declare constraints: 
`IntConstraintFactory` (or short-named `ICF`) to deal with integer variables, 
`SetConstraintsFactory` (or short-named `ISF`) to deal with set variables, 
`SatFactory` to deal with logical expressions (and to a lesser extent `LogicalConstraintFactory`).

For example, the small example presented above is expressed as follow:
```java
Solver solver = new Solver("Small example");
IntVar[] xs = VF.boundedArray("x", 3, 1, 4, solver);
Constraint c1 = IntConstraintFactory.arithm(xs[0], "<", xs[1]);
Constraint c2 = ICF.arithm(xs[1], "<", xs[2]);
```

## Adding constraints to a `Solver`

Creating a constraint is not enough to be taken into account in the solver, it needs to be *posted*.
```java
solver.post(c1, c2);
```

Doing so, the constraint is definitively added to `solver`. 
Indeed, unlike variables, constraint factories do not automatically attached constraint to the solver.



### Specific case: reifying a constraint

As said previously, constraint factories do not posted constraint to the solver.
Indeed, it is possible to *reify* a constraint with a boolean variable: 
- if the constraint is ensured to be always satisfied, the boolean variable is set to `true`, 
- if the constraint is ensured to be always unsatisfied, the boolean variable is set to `false`.

Reifying a constraint is a two-way path:
- if the boolean variable is set to `true`, the constraint has to be satisfied,
- if the boolean variable is set to `false`, the constraint has to be unsatisfied.   

The previous problem can be expressed in a different way (but complicated and less efficient) :
```java
// one way to reify a constraint
BoolVar b1 = VF.bool("b1", solver);
c1.reifyWith(b1);
// another way to reify a constraint, 
// here variable is automatically created
BoolVar b2 = c2.reif();
solver.post(SatFactory.addTrue(b1);
solver.post(SatFactory.addTrue(b2);
```

**Note** that reified constraints should not be posted to the solver, 
otherwise the reification will be useless since the reifying variable will automatically be set to `true`.


# <a name=strategies></a> Strategies

Most of the time, the combination of filtering algorithm of the constraint network is not enough to build a solution by itself.
So, detecting that a problem has no solution or finding a solution require a *search strategy*.
A search strategy aims at making assumptions on variables' domain to trigger propagation and either force failure or build solution.
Each assumption is commonly called a *decision*.
In Choco3, we consider binary decision only : either applied or refuted.
In this way, a binary search tree is build where each decision is a node and each failure or solution is a leaf.

A decision is composed of three objects: 
- a `VariableSelector` which selects the next unassigned variable to *branch on*,
- a `ValueSelector` which chooses the value to associate with the selected variable,
- and a `DecisionOperator` which defines how the variable should be modified wrt the value.

The decisions are then created and managed by an `AbstractStrategy` which is attached to a solver.

`IntStrategyFactory` (or short-named `ISF`), `SetStrategyFactory` (`SSF`) and `RealStrategyFactory` (`RSF`) 
provide pre-defined strategies and, if needed, variable selectors, value selectors and decision operators.

```java
// Indicates that the variable with the smallest domain should be selected
// and assigned to its lower bound
solver.set(IntStrategyFactory.minDom_LB(x1, x2, x3);
```

There exists many pre-defined static and dynamic strategies in the factories, they can be also combined altogether.

**Note that** if no strategy is defined, a default one will be automatically set.
Even if it shows good performance in practice, it never replaces an problem adapted strategy.

**Note that** the default search exploration is *Depth-First Search*.

# <a name=resolution></a> Resolution

Once the model is declared and a strategy is defined, the resolution can be finally be launched thandk to the `Solver` APIs.

The mostly used ones are:
- checking the satisfaction of a problem by finding a solution,
- or attempting the find the optimal value for a given objective variable. 

**Calling `findSolution()`** will attempt to find a solution to the problem. 
It returns `true` if a solution has been found, `false` otherwise.
 
```java
solver.findSolution();
```

If a solution is found, the search loop stops and the solution can be evaluated by calling variables's `getValue()` method:

```java
Solver solver = new Solver("Small example");
IntVar[] xs = VF.boundedArray("x", 3, 1, 4, solver);
solver.post(ICF.arithm(xs[0], "<", xs[1]));
solver.post(ICF.arithm(xs[1], "<", xs[2]));
if(solver.findSolution()){
    System.out.printf("%d < %d < %d %n", xs[0].getValue(), xs[1].getValue(), xs[2].getValue());
}
```

The resolution can be resumed by calling `nextSolution()`.

**Calling `findOptimalSolution(ResolutionPolicy, IntVar)`** will attempt to optimize (wrt `ResolutionPolicy`) the given `IntVar`.

```java
solver.findOptimalSolution(ResolutionPolicy.MINIMIZE, x3);
```

On exit, the last solution found (if any) is the best one.
Since a proof of the optimality is achieved by default, the search loop does not stop on a solution.
However, for easier usage, it is automatically restored on exit and thus, can be evaluated:

```java
Solver solver = new Solver("Small example");
IntVar[] xs = VF.boundedArray("x", 3, 1, 4, solver);
solver.post(ICF.arithm(xs[0], "<", xs[1]));
solver.post(ICF.arithm(xs[1], "<", xs[2]));
solver.findOptimalSolution(ResolutionPolicy.MINIMIZE, x3);
if(solver.getMeasures().getSolutionCount()>0){
    System.out.printf("%d < %d < %d %n", xs[0].getValue(), xs[1].getValue(), xs[2].getValue());
}
```

**Note that** `solver.getMeasures()` gives access to resolution statistics.


There are alternatives to this two methods provided by `Solver`.

## Resolution traces

`Chatterbox` is a factory which provides methods that print to the console (by default) traces related to the resolution.

For instance, one may want to print all the solutions found during resolution, then print the search statistics.
```java
Chatterbox.showSolutions(solver);
solver.findAllSolutions();
Chatterbox.printStatistics(solver);
```

## Limiting the resolution

Since the resolution may take some time, actually Constraint Programming aims at solving combinatorial problems, 
one may want to limit the resolution to certain conditions.
 
For example, to let the solver works for 10 minutes, add the following *stop condition* before launching the resolution:
 
```java
SearchMonitorFactory.limitTime(solver, "10m"); 
solver.findOptimalSolution(ResolutionPolicy.MINIMIZE, x3); 
if(!solver.hasReachedLimit()){
    System.out.printf("Best value for x3 found and proven: %d %n",  xs[2].getValue());   
}
``` 

Then, the solver has 10 minutes to find a solution which minimizes the value assigned to `x3`.
The *if-condition* evaluates the completness of the resolution: if no limit has been reached, thus normal exit occurs, 
and the last solution found is also the optimal one. 
Otherwise, there is no guarantee that either a solution has been found or that the last one is the optimal one (but the last
solution is the best *found so far*).


`SearchMonitorFactory` provides other helpful methods to tweak the search, so does `SearchLoopFactory`.


# <a name=sumup></a> Sums it all up

```java
// Model and solver "Costas array problem"
// https://en.wikipedia.org/wiki/Costas_array
// size of the Costas array.
int n  = 14; 
Solver solver = new Solver("Costas array of size " + n);
// variables which represent the set of points
IntVar[] vars = VariableFactory.enumeratedArray("v", n, 0, n - 1, solver);
// variables which represent the displacement vectors between each pair of dots
IntVar[] vectors = new IntVar[(n*(n-1))/2];
for (int i = 0, k = 0; i < n; i++) {                                                   
	for (int j = i+1; j < n; j++, k++) {                                               
		// the displacement vector between point i and point j
		IntVar d = VF.enumerated("diff"+i+","+j, -n, n, solver);
		// since all points should be different, displacement can not be null
		solver.post(ICF.arithm(d,"!=",0));
		// express the displacement in term of a constraint between the 3 variables
		solver.post(ICF.sum(new IntVar[]{vars[i],d},vars[j]));        
		vectors[k] = VF.offset(d, 2 * n * (j - i));                       
	}                                                                                  
}                                                                                      
// all points should be distinct
solver.post(ICF.alldifferent(vars, "AC"));
// each pairs of points should be distinct too   
solver.post(ICF.alldifferent(vectors, "BC"));
// symmetry-breaking                                          
solver.post(ICF.arithm(vars[0],"<",vars[n-1]));
// limit the resolution to 20 seconds
SMF.limitTime(solver,"20s");         
// select the variables in lexicographic ordering, assign each of them to its lower bound    
solver.set(ISF.lexico_LB(vectors));      
// print the resolution statistics
Chatterbox.showStatistics(solver);
// attemp to find a solution to the problem
solver.findSolution();
// if the problem is feasible, i.e., a solution has been found
if(solver.getMeasures().getSolutionCount()>0){
    //  print the chessboard on the console
     StringBuilder s = new StringBuilder();
     for (int i = 0; i < n; i++) {         
         s.append("|");                    
         for (int j = 0; j < n; j++) {     
             if (j == vars[i].getValue()) {
                 s.append("x|");           
             } else {                      
                 s.append("-|");           
             }                             
         }                                 
         s.append("\n");                   
     }                                     
     System.out.println(s);                                    
}
```