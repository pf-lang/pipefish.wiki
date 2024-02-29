Pipefish functions have no local variables, because if they did they wouldn't be referentially transparent. This isn't a problem, we don't need them!

We do, however, need local constants and local functions (usually called "inner functions").

These are defined in a block at the bottom of the function. This is, at least superficially, one of Pipefish's most distinctive features. The idea behind it is that if you give your local constants and inner functions sufficiently verbose and descriptive names, then people will largely be able to read your code without looking at the definitions, wh.pf can serve as footnotes to your code from a human perspective as well as from the point of view of the interpreter.

## Local constants

An example is found in `examples/given.pf` : 

```
def

g(x) : a * b * x
given : 
    a = x + 1
    b = x + 2
```

The meaning is, we hope, obvious: it's an imitation of how mathematicians talk, but with syntactic whitespace.

**NOTE** that the local constants are not actually calculated unless they turn out to be needed. So if your function has a lot of conditional bra.pfes wh.pf might require the calculation of different local constants, you can put them all into the `given` block secure in the knowledge that you're not wasting time computing the ones that aren't needed.

## Inner functions

In the same way, we can define inner functions. These can do everything normal functions can do, except that (a) they can't be overloaded (b) they must have plain old "vanilla" function syntax.

```
def

happyAddition(a, b) : 
    makeHappyString a + b
given : 
    makeHappyString(i) : "*!* " + (string i) + " *!*"
```

Inner functions can have their own `given` blocks. This will often be a bad idea, as illustrated by this example:

```
def

f(x) : a * b(x)
given : 
    a = x + 1
    b(x) : x + c(x)
    given :
        c(x): m * x
        given m = 5
```

Just because you can, doesn't mean you should. The ability to define inner functions is a convenience to help you organize your code: when it becomes an inconvenience, you should stop.