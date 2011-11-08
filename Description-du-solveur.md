Galak est une refonte du solveur de contraintes Choco.
Certains éléments y sont remaniés, alors que d'autres restent très proches de ce qu'ils pouvaient dans la version 2.1.3 de Choco.

# Le solveur

L'objet `Solver` est l'élement charnière.

On le construit de la manière suivante : 

`Solver solver = new Solver();` 

# Variables
A ce jour, Galak propose 2 types de variables principales, les variables entières et les variables graphes.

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

# Contraintes

# Recherche

# Propagation

# Résolution

 