# Variables
A ce jour, il existe 2 types de variables, les variables entières et les variables graphes.

## Variables entières

Les variables entières sont déclinées sous 3 formes: bornées, énumérées et booléennes.

### variables bornées
Les variables entières à domaine borné, ou variable bornée, prennent leurs valeurs parmi [a,b], où a et b sont des entiers, a < b (le cas où a = b est traité dans les vues). 

Pour créer une variable bornée, il faut faire appel à la factory 'VariableFactory' :

`IntVar v = VariableFactory.bounded("b", 1, 12, solver);` 

Pour créer un tableau de 5 variables bornées de domaine [-2,8] :

`IntVar[] vs = VariableFactory.boundedArray("vs", 5, -2, 8, solver);`

Pour créer une matrice 5x6 de variables bornées de domaine [0,5] :

`IntVar[][] vs = VariableFactory.boundedMatrix("vs", 5, 6, 0, 5, solver);`

### variables énumérées
Les variables entières à domaine énuméré, ou variable énumérée, prennent leurs valeurs parmi [a,b], où a et b sont des entiers, a < b (le cas où a = b est traité dans les vues) ou dans un tableau de valeurs ordonnées {a,b,c,..,z}, où a < b < c ... < z.  

Pour créer une variable énumérée, il faut faire appel à la factory 'VariableFactory' :

`IntVar v = VariableFactory.enumerated("b", 1, 12, solver);` 

`IntVar v = VariableFactory.enumerated("b", new int[]{1,7,8}, solver);` 

Pour créer un tableau de 5 variables énumérées avec le même domaine :

`IntVar[] vs = VariableFactory.enumeratedArray("vs", 5, -2, 8, solver);`

`IntVar[] vs = VariableFactory.enumeratedArray("vs", 5, new int[]{-10, 0, 10}, solver);`

Pour créer une matrice 5x6 de variables énumérées avec le même domaine :

`IntVar[][] vs = VariableFactory.enumeratedMatrix("vs", 5, 6, 0, 5, solver);`

`IntVar[][] vs = VariableFactory.enumeratedMatrix("vs", 5, 6, new int[]{1,2,3,5,6,99}, solver);`

### variables booléennes
Les variables booléennes `BoolVar`, prennent leurs valeurs parmi [0,1]. 

Pour créer une variable booléenne :

`BoolVar b = VariableFactory.bool("b", solver);` 

Pour créer un tableau de 5 variables booléennes :

`BoolVar[] bs = VariableFactory.boolArray("bs", 5, solver);`

Pour créer une matrice de 5x6 variables booléennes :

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

Reified graphs and relation graphs are pretty similar but the first imply `n^2` boolean variables and propagators (that can be entailed), while relation graphs use `1` graph variable and `O(1)` propagators which however run in `O(n^2)` time.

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