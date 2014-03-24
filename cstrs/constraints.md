Constraints define restrictions over variables that must be respected in order to get a feasible solution.
A `Constraint` defines its checker through the method `isSatisfied()` and contains several [propagators](https://github.com/chocoteam/Galak/wiki/Propagators) that will perform filtering over variables' domains.

For instance, if we want an integer variable `total` to be equal to the sum of values of variables in the set `vars`, we can use the sum constraint:

```java
Constraint sum = ConstraintFactory.sum(vars,total,solver);
```

If we then want variables in `vars` to take distinct values we create another constraint:

```java
Constraint allDiff = ConstraintFactory.allDifferent(vars,solver);
```

To be effective, those constraints must be posted to the solver:

```java
solver.post(sum,allDiff);
```

An alternative is to create one empty constraint to which we plug some propagators later, as following:

```java
Constraint c = ConstraintFactory.makeConstraint(solver);
c.addPropagator(PropagatorFactory.sum(vars,total,c,solver);
c.addPropagator(PropagatorFactory.allDifferent(vars,c,solver);
solver.post(c);
```

In such a case the checker of the constraint is given by checking the entailment of each of its propagators. It can thus be slower if the checker is often called (which is not the case in general). The advantage of this framework is the economy of code (less constraints need to be implemented), the avoidance of useless redundancy when several constraints use the same propagators (for instance `IntegerChanneling` constraint involves `AllDifferent` constraint), which leads to better performances and an easier maintenance.