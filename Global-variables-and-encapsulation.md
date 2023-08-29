## Commands and global variables

Earlier in this wiki we introduced global variables and saw how we could change them from the REPL.

We can also access and change global variables from commands, but if we wish to do so we must bring them into the scope of the command using the `global` keyword. An example is given in `examples/globals.ch`:

```
var

animal = "aardvark"

cmd

setAnimal(s string) :
    global animal
    animal = s 

getAnimal :
    global animal
    post animal to Output()
```

This does what you think it would do, as we can demonstrate in the REPL:

```
→ hub run "examples/globals.ch" as "Glob"
Starting script 'examples/globals.ch' as service 'Glob'.
Glob → getAnimal
aardvark
Glob → setAnimal "zebra" 
ok
Glob → getAnimal
zebra
Glob → 
```

## Encapsulation

But given the script above as written, there is no need for those getter and setter commands, because we could just type into the REPL (for example):

```
Glob → animal = "octopus" 
ok
Glob → animal 
octopus
Glob → 
```

We can make variables private from the REPL by using the word `private`. This affects everything from there on down until either the next headword or the end of the script. Let's change the script above by inserting `private` before the variable declaration.

```
var

private

animal = "aardvark"

cmd

setAnimal(s string) :
    global animal
    animal = s 

getAnimal :
    global animal
    post animal to Output()
```

And now we can access the variable only through the commands:

```
Glob → animal 

[0] Error: attempt to access the value of a private or non-existent variable or
constant 'animal' at line 1:0-6 of REPL input

Glob → animal = "whale"                                                                              

[0] Error: attempt to assign the value of a private or non-existent variable or
constant 'animal' at line 1:7 of REPL input

Glob → setAnimal "whale"
ok
Glob → getAnimal 
whale
Glob → 
```

## An explanation

If you're used to other languages, it may seem very strange that the lowest level at which you meet encapsulation in Charm is the global variables of a service. And yet at any lower level (i.e. Functional Charm) all values are immutable and nothing needs to be encapsulated. An entire Charm service with its mutable variables is therefore the _lowest_ level in the language at which we encounter mutable state in need of protection.