A propagator filters values from variable domain.
The following services are required:
* implementing toString(),
* implementing isEntailed()
* setting the priority of the propagator,
* setting the conditions of propagation,
* implementing the filtering algorithm.

A service is optional, advising the propagator of domain modifications.

The [PropNotEqualX_Y](https://github.com/chocoteam/Galak/blob/develop/solver/src/main/java/solver/constraints/propagators/binary/PropNotEqualX_Y.java) is taken as a running example.

# Entailment

This method is required for both satisfaction checking and reification.
The methods returns a ESat object, that can take 3 distinct values: TRUE, FALSE and UNDEFINED    

    public ESat isEntailed() {
        if ((x.getUB() < y.getLB()) ||
                (y.getUB() < x.getLB()))
            return ESat.TRUE;
        else if (x.instantiated()
                && y.instantiated()
                && x.getValue() == y.getValue())
            return ESat.FALSE;
        else
            return ESat.UNDEFINED;
    }


## Satisfaction

## Reification

# Priority
Source: [Efficient Constraint Propagation Engines](http://ww2.cs.mu.oz.au/~pjs/papers/toplas08.pdf)

A propagator comes with a priority.
There are seven of them : unary, binary, ternary, linear, quadratic, cubic, very_slow.
>The names are meant to represent the arity of the constraint
(that is, the number of its variables), and then the asymptotic runtime of the
propagator, once the constraint can handle n variables.
(Source: [EEfficient Constraint Propagation Engines](http://ww2.cs.mu.oz.au/~pjs/papers/toplas08.pdf))

The priority must be carefully chosen, it serves as positioning the propagator among the other propagators of a model, and helps selecting the next propagator to execute during fix-point reaching.

# Propagation condition
A propagator reacts on event occurring on its variable.
To be accurate, one must define the set of depending event, that is, the type of event the propagator can filter on.
  

# Implementing filtering algorithm

## Removed values

## Deactivate a propagator

## advising a propagator
