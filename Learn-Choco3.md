This document is related to [Choco3](www.choco-solver.org) a Java library for Constraint Programming (CP).
This is document is a tutorial, it is designed to be step-by-step instructions specifically created to walk a beginner through particular tasks from beginning to end. It aims at avoid common pitfalls and to highlight key concepts. 

***
**This tutorial is not about Constraint Programming.**
However, some aspects of the paradigm are presented here to clarify some points.
***

**Table of Contents**

- [Solver](#solver) 
- [Variables](#variables)
- [Constraints](#constraints)
- [Strategies](#strategies)
- [Resolution](#resolution)

# <a name=solver></a>Solver

The `Solver` is the header component in Constraint Programming libraries.
In Choco3, it stores the variables and constraints which define the problem to solve with but also drives the resolution.

An instance of `Solver` is created with:

```java 
Solver aSolver = new Solver("My solver");
```

Giving a name to a `Solver` is optional. If a solver is not named, a default one will be generated automatically.
In the `Solver`'s constructor, internal structures are initialized with default values, most of them can be modified later on. 


# <a name=variables></a> Variables

A variable is the *unknown* of a problem.
Each variable is created with an initial domain, explicitly describing the values this variable can be assigned to.
There are four types of variables in Choco3: *integer variable*, *boolean variable*, *set variable* and *real variable*.

### Integer variable

An integer variable declares a domain only composed of `int`s.
Such a variable is said to be instantiated when its domain is reduced to a single value.

Here is the code to declare a variable named "x1" which can take its value between 1 and 5.
```java
// x1 can take its value in [1,5]
IntVar x1 = VariableFactory.bounded("x1", 1, 5, aSolver);
```

The first argument is the name of the variable, the second is the domain's lower bound (`1`), the third is the domain's upper bound (`5`) and the last one is the declaring solver. 
A variable can only be declared in a single solver.

To declare a variable, the `VariableFactory` (or short-named `VF`) is required, it provides many ways to declare integer variable:

```java
// x2 can take its value in {2,4,5,7}
IntVar x2 = VF.enumerated("x2", new int[]{2,4,5,7}, aSolver);
// x3 is a constant with only one value in its domain
IntVar x3 = VF.fixed("x2", 8, aSolver);
```

***
**Bounded or enumerated?**
Most of the time, declaring a *bounded* domain variable is recommended when the domain is very large. 
Indeed, an *enumerated* domain will store all values, whereas *bounded* one will only store the two bounds.
However, there is no way to make holes in the domain of a *bounded* variable.

This should be kept in mind when declaring integer variables.
***




# <a name=constraints></a> Constraints

# <a name=strategies></a> Strategies

# <a name=resolution></a> Resolution