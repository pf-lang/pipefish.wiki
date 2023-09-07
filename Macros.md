By treating bit of Charm code as Charm data, we can extend the language in ways that functions alone would not allow.

To fully exploit this we would need some sort of library for manipulating abstract syntax trees. However, the few basic features built in will in fact meet most reasonable and many unreasonable requirements.

## `ast`, `code`, and `eval`.

Examples are given in the file `examples/macros.ch`. Let's look at the first few lines:

```
var // Some variables for demonstration purposes.

x = 42
c code? = NULL

def // Our first macro.

capture (exp ast) : exp
```

When an argument in a type signature is given the (pseudo)type `ast`, that means that at the calling site of the macro, then whatever expression appears as the parameter passed to that argument is not evaluated, but turned into a value of type `code`. It is exactly the presence of `ast` in the type signature that makes something a macro. A code value can be evaluated by `eval` just like a string can.

Perhaps this is easier demonstrated than explained. If we try this out in the REPL ...

```
→ hub run "examples/macros.ch" as "Mcr"                                           
Starting script 'examples/macros.ch' as service 'Mcr'.
Mcr → c = capture (2 + 2)                                                         
ok
Mcr → c
code (2 + 2)
Mcr → eval c 
4
Mcr → c = capture (x = 99)    
ok
Mcr → c 
code (x = 99)
Mcr → eval c 
ok
Mcr → x 
99
Mcr → 
```

## `varname`

Evaluating a code value with `eval` is all very well if you want to treat it as an expression. But what if you want to treat it as something to be assigned to? Then you unpack it not with the `eval` prefix but the suffix `varname`.

Consider the following macro, which imitates the Σ operator, so that `total i * i of i over 1:11` returns the sum of the square of the first ten natural numbers.

```
total (exp ast) of (ix ast) over (p pair):
    (while condition do action to p[0], 0)[1]
given:
    condition(j, s): j < p[1]
    action(ix varname, s) : (eval ix) + 1, s + (eval exp)
```

The crucial line is `action(ix varname, s) : (eval ix) + 1, s + (eval exp)`. On the right-hand side of the function definition, `ix`, like `x` is evaluated as an expression. But on the left hand side, `action(ix varname, s)`, it is being used as a name. So when we call `total i * i of i over 1:11`, the line `action(ix varname, s) : (eval ix) + 1, s + (eval exp)` works just as though we had written `action(i, s) : i + 1, s + i + 1`, turning it into a perfectly normal `while` loop.

## `varref`

As the highest form of juju, we may wish to treat a `code` object as the name of a variable _in the calling environment_. Consider the remaining macros:

```
zero (v ast) :
    v varref = 0

(v ast) ++ :
	v varref = (eval v) + 1

doThingsToX :
    global x
    zero x 
    x ++
    post x to Output()
```

If you call `doThingsToX`, then it will as you would hope end up with the global variable `x` set to 1. But now consider if you used `varname` instead of `varref`. The the `zero` function would create a local variable called `x`, set it to zero, and throw it away, and the `++` operator would create a local variable called `x`, try and evaluate `x + 1`, find that `x` has no value, and return an error.
