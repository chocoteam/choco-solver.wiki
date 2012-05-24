## Events

A propagator define a filtering algorithm which removes values, that it considers as infeasible, from variables' domains.

A propagator defines

## initialize()

Which initialize the internal data structure of the propagator (without any filtering!!!).
This method is called at the first awakening of the propagator.

## propagate()

`public void propagate() throws ContradictionException`

Apply the general filtering defined by the constraint, i.e. remove infeasible values from variables' domains.
Most of the time it is only called just after `initialize()`, when the propagator awakes.

For some global propagators (used in global constraints) it is important, for efficiency purpose, not to apply the filtering algorithm each time a variable has been changed (some fine events occur).

In such a case, a fast/fine filtering can be performed within the method `propagateOnRequest()` (described below) which will schedule a call to `propagate()`. Most of the time, it is necessary to treat every fine event before running the global filtering algorithm (this is done by default but can be redefined).

// TO REMOVE AFTER CPRU VALIDATION
Pour certains propagateurs globaux (définis dans les contraintes globales), il est primordial, pour des raisons d'efficacité, de ne pas appliquer l'algorithme de filtrage sur chaque événement intervenant sur les variables impliquées. Dans ce cas, le filtrage rapide/fin peut être effectué au coup par coup dans la méthode `propagate()` (décrite ci-après) qui planifiera un appel à `propagate()`. Souvent, il est alors indispensable d'avoir traité tous les événements fins avant de lancer l'algorithme de filtrage (ceci est géré par défaut dans le moteur de propagation, mais peut-être redéfini). 


## propagateOnRequest(...)

`public void propagateOnRequest(IRequest<IntVar> request, int varIdx, int mask) throws ContradictionException`

Reacts to a fine event of a variable implied by the propagator.

The description of events to which the propagator should react to is done through 
`public int getPropagationConditions(int vIdx) ` which give the reaction mask of the propagator for variable whose index is `vIdx`.

For instance, a propagator reacting to instantiation events and lower bound modification only 
(propagator `PropGreaterOrEqualXC` for instance) state the following mask:
`EventType.INSTANTIATE.mask + EventType.INCLOW.mask`.


A modified variable informs involved propagators that it has been modified.
For this, it tells the event it has been subjected to. Such an event is a bit complex. First it contains all events the variable has been subjected to that have not been treated by the propagator yet. Second, it also includes induced events.

_give an exemple_

 
When `propagateOnRequest(...)` is called, such an event is given as a parameter. 
The propagator then considers this event to have the appropriate reaction.

**BEWARE** : comme l'événement est complexe (agrégation des événements subis et induits), le propagateur peut réagir à plusieurs événement lors d'un appel (c'est d'ailleurs l'objectif). Au développeur du propagateur de tenir compte de cette information pour la traiter le plus efficacement.

## forcePropagate()
`forcePropagate();`

This method enables to schedule the call of the filtering defined in `propagate()` in the propagation engine.

### Comment obtenir ...

**Les valeurs supprimées** Les valeurs supprimées (le `delta`) d'une variable peuvent être itérées et traitées dans un propagateur en déclarant une **procédure** (implémentant `IntProcedure`, `UnaryIntProcedure`, `BinaryIntProcedure` ou `TernaryIntProcedure`).
Cette procédure est passé à la requête pour être appliquée à chaque valeur supprimée.

1. Créer une procédure qui affiche dans la console la valeur supprimée:

        private static class MyProcedure implements UnaryIntProcedure<IntVar>{

            IntVar var;

            @Override
            public UnaryIntProcedure set(IntVar intVar) {
                this.var = intVar;
                return this;
            }

            @Override
            public void execute(int i) throws ContradictionException {
                System.out.printf("%d has been removed from the domain of %s\n", i, var);
            }
        }

2. La déclarer dans le propagateur:

        final MyProcedure myproc = new MyProcedure();

3. La passer à la requête qui l'appliquera à chaque valeur supprimée:  

        request.forEach(myproc.set(request.getVariable()));

