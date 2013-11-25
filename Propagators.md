A propagator filters values from variable domain.
The following services are required:
* implementing `toString()`,
* implementing `isEntailed()`,
* setting the priority of the propagator,
* setting the conditions of propagation,
* implementing the filtering algorithm.

A service is optional, advising the propagator of domain modifications.

# Entailment

This method is required for both satisfaction checking and reification.
It checks the current domains and returns an [ESat](https://github.com/chocoteam/Galak/blob/develop/solver/src/main/java/choco/kernel/ESat.java) object.
* `TRUE` : Current domain variable enables to say that the propagator is satisfied (even if all variables are not instantiated) 

> X!=Y, and X={1,2}, Y={3,4}.  

* `FALSE` : Current domain variable enables to say that the propagator is not satisfied.

> X==Y, and X={1,2}, Y={3,4}.  

* `UNDEFINED` : Nothing can be deduce from the current domain state.

> X!=Y, and X={1,2}, Y={2,3}.      

At least, a propagator must answer TRUE or FALSE when completely instantiated.

```java
public ESat isEntailed() {
        if ((x.getUB() < y.getLB()) || (y.getUB() < x.getLB()))
            return ESat.TRUE;
        else if (x.instantiated() && y.instantiated() && x.getValue() == y.getValue())
            return ESat.FALSE;
        else
            return ESat.UNDEFINED;
    }
```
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

```java
    public int getPropagationConditions(int vIdx) {
        return EventType.INSTANTIATE.mask;
    } 
```
where `vIdx` is the index of the variable within the propagator. 

More complex code can be executed, enabling dynamic events set. 

# Implementing filtering algorithm

The aim of a propagator is to remove values from variable domain.
This is achieved calling `propagate(int mask)` and `propagate(int vidx, int evtmask)` methods.
This methods are called directly by the user but are scheduled by the propagation engine.

* `propagate(int mask)`: Trigger a global filtering algorithm (on all variables). `mask` can take two values: `FULL_PROPAGATION` and `CUSTOM_PROPAGATION`. Thus, its objective is twofold. First (`FULL_PROPAGATION`), it is called on the initial propagation of the propagator, that is, when the propagator is activated within the solver. On the initial propagation, variables associated to the propagator need to be coherent with the semantic of the propagator, and the filtering algorithm is applied "from scratch" (considering current variable domain).
Second (`CUSTOM_PROPAGATION`), this method is called on incremental propagation. For some complex propagator, such as AllDifferent one, it can be worth to trigger the global filtering algorithm only when **all** domain modification occurring on its variables have been treated. On that case, the propagator can be executed efficiently (every pending events have been considered, internal data structure could have been updated) once (instead of being executed on every single event).
Most of the time, `FULL_PROPAGATION` covers `CUSTOM_PROPAGATION`, that is, on a call to `CUSTOM_PROPAGATION`, a initialize phase can be avoided.

**Important**: No data structure shoudl be created during the awaking call. 

* `propagate(int vidx, int evtmask)`: this enables to execute filtering algorithm on a variable domain modification. The variable `vidx` has been modified, the maks of the event received (`evtmask`) allows to finely react to the modification. [list of available event type](https://github.com/chocoteam/Galak/blob/develop/solver/src/main/java/solver/variables/EventType.java).
One can also call `propagate(int mask)` indirectly by calling `forcePropagate(int evtmask)`.
This delay the call of `propagate(int mask)` to the last pending event of the propagator. 

## Removed values
If necessary, a propagator can reach values removed from variables (one or more).
This is done by declaring DeltaMonitor.
For instance, to observe removed values from integer variables:

```java
    protected final IIntDeltaMonitor[] idms;
    
    // in the constructor
    this.idms = new IIntDeltaMonitor[this.vars.length];
    for (int i = 0; i < this.vars.length; i++) {
        idms[i] = this.vars[i].monitorDelta(this);
    } 
```

Obviously, the propagation condition should be include remove mask.
   
```java 
   // ... in the propagate(int vidx, int evtmask)
   idms[varIdx].freeze();
   idms[varIdx].forEach(remProc.set(varIdx), EventType.REMOVE);
   idms[varIdx].unfreeze();
```

The delta monitor defines a method `forEach(IntProcedure proc, EventType eventType)` that take an `IntProcedure` and the mask received as parameters; it applies the `IntProcedure` on every removed values.
The methods `freeze()` and `unfreeze()` are required to avoid iterating on previously treated values.

## Deactivate a propagator
On a branch, one can passivate a propagator. It will no react on event anymore. 
This is useful when a propagator is entailed, and do not require to react on variable modification anymore.
This is done calling `setPassive()`.
When setting passive, a propagator can not be reactivated manually, this is done by the solver automatically.

## advising a propagator
Advising a propagator is also possible (and optional) using `advise(int vidx, int evtmask)`.
This enables taking into account variable modification and decide wether or not the propagator should be scheduled. 
It comes with two restrictions:
* a call to super methode is mandatory,
* filtering is forbidden.
A good example of use is to update internal structure and decide wether or not the propagator should be scheduled (because it can filter values). 

## Cause of filtering
Domain modification methods require a paramater `Cause cause` that should be set to `aCause`.
`aCause` is a internal variable of propagator and should not be modified.

# Method calls
On a domain modification, iteration over active propagators is done.
//todo
