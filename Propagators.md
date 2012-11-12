A propagator filters values from variable domain.
The following services are required:
* implementing toString(),
* implementing isEntailed()
* setting the priority of the propagator,
* setting the conditions of propagation,
* implementing the filtering algorithm.

A service is optional, advising the propagator of domain modifications.

# Entailment

This method is required for both satisfaction checking and reification.
It checks the current domains and returns an [ESat](https://github.com/chocoteam/Galak/blob/develop/solver/src/main/java/choco/kernel/ESat.java) object.
* TRUE : Current domain variable enables to say that the propagator is satisfied (even if all variables are not instantiated) 

> X!=Y, and X={1,2}, Y={3,4}.  

* FALSE : Current domain variable enables to say that the propagator is satisfied not satisfied.

> X==Y, and X={1,2}, Y={3,4}.  

* UNDEFINED : Nothing can be deduce from the current domain state.

> X!=Y, and X={1,2}, Y={2,3}.      

At least, a propagator must answer TRUE or FALSE when completely instantiated.

    public ESat isEntailed() {
        if ((x.getUB() < y.getLB()) || (y.getUB() < x.getLB()))
            return ESat.TRUE;
        else if (x.instantiated() && y.instantiated() && x.getValue() == y.getValue())
            return ESat.FALSE;
        else
            return ESat.UNDEFINED;
    }
Example of code for [PropNotEqualX_Y](https://github.com/chocoteam/Galak/blob/develop/solver/src/main/java/solver/constraints/propagators/binary/PropNotEqualX_Y.java).

## Reification
When a propagator is linked to a boolean with a reified propagator, some filtering rules can be applied depending on its entailment. 
For instance, when one posts:
> b1 <=> X!=Y

If the current domains are X={1,2}, Y={3,4}, the boolean b1 can be set to true.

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
One must define the set of depending events, that is, the type of event the propagator can filter on.
For instance, [PropNotEqualX_Y](https://github.com/chocoteam/Galak/blob/develop/solver/src/main/java/solver/constraints/propagators/binary/PropNotEqualX_Y.java) reacts on instantiation :

    public int getPropagationConditions(int vIdx) {
        return EventType.INSTANTIATE.mask;
    } 
where vIdx is the index of the variable within the propagator. 

More complex code can be executed, enabling dynamic events set. 

# Implementing filtering algorithm

The aim of a propagator is to remove values from variable domain.
This is done calling `propagate(...)` methods.
There are two of them : _coarse_ filtering, and _accurate_ filtering.  

## Removed values

## Deactivate a propagator

## advising a propagator

## Cause of filtering