## Les événements

Un propagateur définit un algorithme de filtrage qui supprime du domaines des variables qu'ils déclarent les valeurs impossibles.

Un propagateur définit

## initialize()

Initialise la structure interne d'un propagateur (sans propager quoique ce soit!!). 
Cette méthode est appelée au premier réveil du propagateur.

## propagate()

`public void propagate() throws ContradictionException`

Applique le filtrage générale définit par la contrainte.
Il s'agit d'étudier de filtrer les valeurs impossibles des domaines des variables impliquées.
La plupart du temps, cette méthode n'est appelée qu'à la suite de la méthode `initialize()`, au réveil du propagateur.
Pour certains propagateurs globaux (définis dans les contraintes globales), il est primordial, pour des raisons d'efficacité, de ne pas appliquer l'algorithme de filtrage sur chaque événement intervenant sur les variables impliquées. 
Dans ce cas, le filtrage rapide/fin peut être effectué au coup par coup dans la méthode `propagateOnRequest(...)` (décrite ci-après) qui schédulera un appel à `propagate()`. Souvent, il est alors indispensable d'avoir traiter tous les événements fins avant de lancer l'algorithme de filtrage (ceci est gérer par défaut dans le moteur de propagation, mais peut-être redéfini). 


## propagateOnRequest(...)

`public void propagateOnRequest(IRequest<IntVar> request, int varIdx, int mask) throws ContradictionException`

Réagit à un événement particulier intervenant sur l'une des variables impliquées dans le propagateur.

La description des événements auxquels réagit un propagateur est faite via la méthode `public int getPropagationConditions(int vIdx) `, elle permet d'indiquer, par variable (via `vIdx`, l'index de la variable dans le propagateur), le masque de réaction du propagateur par variable impliquée.
Par exemple, un propagateur réagissant uniquement à l'instanciation et à la modification de la borne inférieure (comme `PropGreaterOrEqualXC` par exemple) déclare le masque d'abonnement suivant: `EventType.INSTANTIATE.mask + EventType.INCLOW.mask`.
Cela permet au propagateur de ne recevoir que les événements du type instanciation ou modification de la borne inférieure intervenant sur la variable `vIdx`.


Une variable modifiée indique aux propagateurs qui la déclarent qu'elle a été modifiée. Pour ce faire, elle leur passe l'événement qu'elle a subi. 
Cet événement est complexe: d'une part il mémorise les événements subis non encore traités par le propagateurs, mais il contient également les événements induits. 
Lors de l'apple à `propagateOnRequest(...)`, cet événement complexe est passé en paramètre. Le propagateur se base alors lui pour réagir au mieux à l'événement subi. 

**ATTENTION** : comme l'événement est complexe (agrégation des événements subis et induits), le propagateur peut réagir à plusieurs événement lors d'un appel (c'est d'ailleurs l'objectif). Au dévéloppeur du propagateur de tenir compte de cette information pour la traiter le plus efficacement.


`forcePropagate();` : cette méthode permet de schéduler l'appel au filtrage défini dans `propagate()` dans le moteur de propagation.


### How to get ...

**Removed values.** The removed values can be iterated and considered by the propagator by declaring a procedure (implementing `IntProcedure`, `IntProcedure1`, `IntProcedure2` or `IntProcedure3`).This procedure will be applied on each removed value.

Step one, create a procedure printing the value removed :

    private static class MyProcedure implements IntProcedure1<IntVar>{

        IntVar var;

        @Override
        public IntProcedure1 set(IntVar intVar) {
            this.var = intVar;
            return this;
        }

        @Override
        public void execute(int i) throws ContradictionException {
            System.out.printf("%d has been removed from the domain of %s\n", i, var);
        }
    }

Step two, declare it in the propagator class:

    final MyProcedure myproc = new MyProcedure();

Step three, override the variable and iterate over removed values:

    request.forEach(myproc.set(request.getVariable()));

