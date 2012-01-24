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

## Variables graphes

### Graphe Relationnel (ou graphe de réification)
On peut utiliser une variable graphe `G` pour modéliser des relations liant d'autres variables `v`. Pour cela il faut définir une Relation `R`:

- Chaque noeud `x` du graphe représente une variable `v_x`

- Chaque arc `(x,y)` du graphe représente l'application de la relation `xRy`

- L'absence d'arc `(x,y)` peut représenter l'application de la négation de `xRy` ou rien du tout.

Par exemple la contrainte `NValue` qui assure que `NVal` valeurs sont présentes dans un tableau `intVars` de variables entières se reformule ainsi:

`GraphRelation relation = GraphRelationFactory.equivalence(intVars);` // la sémantique d'un arc est la relation d'équivalence

`GraphConstraint graphNValues = makeConstraint(intVars, relation, solver);`// création d'une contrainte de graphe assurant la relation d'équivalence

`graphNValues.addProperty(GraphProperty.K_CLIQUES, NVal);` // reformulation de `NValues` : le graphe contient `NVal` cliques

L'élégance de ce modèle est qu'il reste le même dans le cas de variables vectorielles (`NVector`)
On voit peut voir cela comme une reformulation réifiée du problème (l'arc (x,y) est présent ssi x=y) mais à la différence d'une telle décomposition, ici le problème est traité de manière globale à l'aide d'algorithmes issus de la Théorie des Graphes.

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