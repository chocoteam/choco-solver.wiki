Les vues sont des variables particulières qui associent une transformation à une variable ([Views and Iterators for Generic Constraint Implementations](http://web.it.kth.se/~cschulte/paper.php?id=SchulteTack:CICLOPS:2005)).
Les vues sont des variables entières particulières, elles peuvent donc être utilisées dans les contraintes.
Leurs domaines sont implicitement définis par la (ou les) variable(s) impliquée(s) et l'opération définies.
Les vues sont combinables : `IntVar x = Views.sqr(Views.abs(Views.sum(y,z)))`. 

1. x is a constante.

`IntVar x = Views.fixed(1, solver);`

1. x  = y + 2
`IntVar x = Views.offset(y, 2);`

1. x = -y

`IntVar x = Views.minus(y);`

1. x = 3*y

`IntVar x = Views.scale(y, 3);`

1. x = |y|

`IntVar x = Views.abs(var);`

1. x = y^2

`IntVar x = Views.sqr(y);`

1. x = y + z

`IntVar x = Views.sum(y,z);`

1. x = max(y,z)

`IntVar x = Views.max(v1,v2);`