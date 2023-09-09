It isn't possible to have an actual loop in a function. If you did, some value would have to change each time you went round the loop (or it would be an infinite loop) and so the function would no longer be referentially transparent. This may seem like a tough restriction on what you can do with functions, but it is only a technical restriction: Charm provides iterators that do everything you've come to expect from loops.

## The `while` iterator

This has the type signature `while (p func) do (f func) to (x tuple)`. It takes a condition, a function, and a piece of data, and returns the value you would get if you applied the function to the data, and then applied the function to the result of that, and then applied the function to the result of *that*, and so on, until the condition no longer holds.

As a demonstration, let's write a function using a `while` loop that adds up the numbers from 1 to n.

```
def

triangularNumber(n int) : 
    (while condition do action to 1, 0)[1]
given : 
    condition(counter, total) : counter <= n
    action(counter, total) : counter + 1, total + counter
```

So for example if `n` is `3`, then `(while condition do action to 1, 0)` will return `4, 6`. We then index the resulting tuple because we're not interested in the final value of the "counter".

## The `for` iterator

That particular iteration could have been done more conveniently with the `for` iterator.

```
betterTriangularNumber(n int) : 
    for i over 1::(n + 1) do addI to 0
given : 
    addI(x) : x + i
```

It is good to use inner functions like this for clarity, because you can give them names, but sometimes it is convenient to use anonymous functions instead. This would do the same thing:

```
shorterTriangularNumber(n int) : 
    for i over 1::(n + 1) do (func(x) : x + i) to 0
```

## The pipe operator `->`

This is not an iterator, but has so much in common with the remaining entries on this page that it should be dealt with here.

The `->` operator takes a value, on the left, and insets it into a function, on the right. So for example `5 -> triangularNumber` is just the same as `triangularNumber 5`.

This is useful because it allows us to talk about operations on data from left to right. An expression like `"hElLo wOrlD" -> toLowerCase -> reverse -> capitalizeInitials -> reverse` is easier to read, and for you to evaluate as `"hellO worlD"`, than if it was written as `reverse capitalizeInitials reverse toLowerCase "hellO worlD"`.

Instead of a function, we can write an expression which uses the word `that`: for example `3 -> that + 5 -> that * that` will evaluate to 64.

## The map operator `>>`

This takes a list on the left and a function on the right, and returns the result of applying the function to each element of the list. So `[1, 2, 3, 4, 5] >> triangularNumber` would evaluate to `[1, 3, 6, 10, 15]`.

Again, we can use the `that` keyword to write mapping expressions: `[1, 2, 3, 4, 5] >> that + 5 >> that * that` would evaluate to `[36, 49, 64, 81, 100]`.

## The filter operator `?>`

This This takes a list on the left and a function returning a boolean value on the right, and returns those elements for which the application of the function to the element returns `true`. So for example `[1, 2, 3, 4, 5] ?> that % 2 == 1` will select the odd elements and return `[1, 3, 5]`. 