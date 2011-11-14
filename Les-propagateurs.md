## propagate()

`public void propagate() throws ContradictionException`

## propagateOnRequest(...)

`public void propagateOnRequest(IRequest<IntVar> request, int varIdx, int mask) throws ContradictionException`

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

