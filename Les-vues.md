Ref.: [Views and Iterators for Generic Constraint Implementations](http://web.it.kth.se/~cschulte/paper.php?id=SchulteTack:CICLOPS:2005)

Views are particular integer variables, they can be used inside constraints.
Their domains are implicitly defined by a function and implied variables.

* x is a constante : `IntVar x = Views.fixed(1, solver);`

* x  = y + 2 :
`IntVar x = Views.offset(y, 2);`

* x = -y :
`IntVar x = Views.minus(y);`

* x = 3*y :
`IntVar x = Views.scale(y, 3);`

* x = |y| :
`IntVar x = Views.abs(var);`

* x = y^2 :
`IntVar x = Views.sqr(y);`


Views can be combined : `IntVar x = Views.sqr(Views.offset(Views.scale(y,2),5))`. 