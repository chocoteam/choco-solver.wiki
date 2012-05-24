# Variables
Up to now, two Galak includes two types of variables: integer variables and graph variables.
Set variables should be easily developed from graph variables.
Real variables are not present currently and should not be included. Instead, a bridge between Galak and IBEX (solver over continuous domains) is planned.

## Integer variables

Integer variables exist in 3 different forms: bounded, enumerated or boolean.

### Bounded variables
Bounded (integer) variables take their value in [a,b] where a and b are integers such that a < b (the case where a = b is handled through views). Those variables are pretty light in memory (the domain requires two integers) but cannot represent holes in the domain.

To create a bounded variable, the `VariableFactory` should be used:

`IntVar v = VariableFactory.bounded("v", 1, 12, solver);` 

To create an array of 5 bounded variables of initial domain [-2,8]:

`IntVar[] vs = VariableFactory.boundedArray("vs", 5, -2, 8, solver);`

To create a matrix of 5x6 bounded variables of initial domain [0,5] :

`IntVar[][] vs = VariableFactory.boundedMatrix("vs", 5, 6, 0, 5, solver);`

### Enumerated variabes
Integer variables with enumerated domains, or enumerated variables, take their value in [a,b] where a and b are integers such that a < b (the case where a = b is handled through views) 
or in an array of ordered values {a,b,c,..,z}, where a < b < c ... < z.
Enumerated variables provide more information than bounded variables but are heavier in memory (usually the domain requires a bitset).


To create an enumerated variable, the 'VariableFactory' should be used:

`IntVar v = VariableFactory.enumerated("v", 1, 12, solver);` 

which is equivalent to `IntVar v = VariableFactory.enumerated("v", new int[]{1,2,3,4,5,6,7,8,9,10,11,12}, solver);` 

To create a variable with holes in its initial domain:

`IntVar v = VariableFactory.enumerated("v", new int[]{1,7,8}, solver);` 

To create an array of 5 enumerated variables with same domains:

`IntVar[] vs = VariableFactory.enumeratedArray("vs", 5, -2, 8, solver);`

`IntVar[] vs = VariableFactory.enumeratedArray("vs", 5, new int[]{-10, 0, 10}, solver);`

To create a matrix of 5x6 enumerated variables with same domains:

`IntVar[][] vs = VariableFactory.enumeratedMatrix("vs", 5, 6, 0, 5, solver);`

`IntVar[][] vs = VariableFactory.enumeratedMatrix("vs", 5, 6, new int[]{1,2,3,5,6,99}, solver);`

### Boolean variables

Boolean variables, `BoolVar`, take their value in [0,1]. 

To create a new boolean variable:

`BoolVar b = VariableFactory.bool("b", solver);` 

To create an array of 5 boolean variables:

`BoolVar[] bs = VariableFactory.boolArray("bs", 5, solver);`

To create a matrix of 5x6 boolean variables:

`BoolVar[] bs = VariableFactory.boolMatrix("bs", 5, 6, solver);`

## Graph variables

A graph variable `GV` is a kind of set variable designed to model graphs.
It is defined by two graphs: 

* the envelope `G_E` contains nodes/arcs that potentially figure in at least one solution

* The kernel `G_K` contains nodes/arcs that figure in every solutions. 

Initially `G_K` is empty while `G_E` is set to an initial domain. Then, decisions and filtering algorithms will remove nodes/arcs from `G_E` and add some others to `G_K`.
A graph variable `GV=(G_E,G_K)` is instantiated iff `G_E = G_K`.

We distinguish two kind of graphs, `DirectedGraphVar`and `UndirectedGraphVar`. Then for each kind, several data structures are available and can be found in enum `GraphType`. For instance `MATRIX` involves a bitset representation while `LINKED_LIST` involves linked lists and is much more appropriate for sparse graphs.

### Reification graph
A graph variable `GV=(G_E,G_K)` can be used to model a matrix `B`of boolean variables. 

- Each arc `(x,y)` corresponds to the boolean variable `B[x][y]`.

* `(x,y) not in G_E => B[x][y] is false`

* `(x,y) in G_K => B[x][y] is true`

This channeling is very easy to set:

`UndirectedGraphVar GV = new UndirectedGraphVar(B.length);`

`Constraint c = ConstraintFactory.makeConstraint(solver);`// create an empty default constraint 

`c.addPropagator(PropagatorFactory.graphBooleanChanneling(GV,B,solver);` // channeling between `B` and `GV`

### Relation graph
A graph variable `GV=(G_E,G_K)` can be used to model a binary relation `R` between a set of variables `V`. 

- Each node `x` represents the variable `V[x]`. If `x` is not in `G_E` then it is not concerned by the relation R.

- Each arc `(x,y)` of `G_E` represents the potential application of `xRy`.

- Each arc `(x,y)` not in `G_E` represents either `x(!R)y`, either nothing (depending of whether `!R` is defined or not, like reifications and half reifications).

- Each arc `(x,y)` of `G_K` implies the application of `xRy`.

For instance the global constraint `NValue(V,N)` which ensures that variables in `V` take exactly `N` different values can be reformulated by: 

`GraphRelation relation = GraphRelationFactory.equivalence(V);` // the meaning of an arc is the equivalence relation

`UndirectedGraphVar GV = new UndirectedGraphVar(V.length);`

`Constraint nValues = GraphConstraintFactory.nCliques(GV,N,solver);`// the graph `GV`must contain `N`cliques 

`nValues.addPropagator(PropagatorFactory.graphRelationChanneling(GV,V,R,solver);` // channeling between `V` and `GV`

The good thing is that such a model remains valid en case of vectorial variables (`NVector` constraint).

Relation graphs can be seen as a kind of reification but they require only 
`1` graph variable and `O(1)` propagators running in `O(n^2)` time, whereas a reified approach would imply `n^2` boolean variables and propagators. Moreover, relation graphs treat the problem globally through graph theory's algorithms.

## Diagramme de séquence de modification d'une variable

![Cause -> Variable : modify
loop for each recorder
Variable -> Recorder : before modification
Recorder -> Variable:
end
alt : inconsistent
Variable -> Explainer : explain FAIL
else : consistent
note over Variable: remove values\n maintain delta\n compute event
alt : promotion
note over Variable : forget CAUSE
end
loop for each recorder
Variable -> Recorder : after modification
note over Recorder: notify
Recorder -> Variable :
end
Variable -> Explainer : explain SUCCESS
Explainer -> Variable:
Variable -> Cause: ](http://www.websequencediagrams.com/cgi-bin/cdraw?lz=Q2F1c2UgLT4gVmFyaWFibGUgOiBtb2RpZnkKbG9vcCBmb3IgZWFjaCByZWNvcmRlcgoAIAktPiBSAA4HIDogYmVmb3JlADYGaWNhdGlvbgoAFgkAVQs6CmVuZAphbHQgOiBpbmNvbnNpc3RlbnQASw1FeHBsYWluAFQFZQAGBiBGQUlMCmVsc2UgOiAALAtub3RlIG92ZXIAWAogcmVtb3ZlIHZhbHVlc1xuIG1haW50YWluIGRlbHRhXG4gY29tcHV0ZSBldmVudACBBgdwcm9tbwCBMgUAQRIgOiBmb3JnZXQgQ0FVU0UAgT4FAIFxLmFmdGVyAIIQDgCBMAoAgj8IOiBub3RpZnkAgiQVIACCNAYAggcgU1VDQ0VTUwoAgjkKAIJwDQCDMgwAg3cFOiA&s=modern-blue)