This page explains the built-in types of Charm's type system: user-defined types (structs and enums) have their own page. There are a few built-in types that we also won't mention here, such as `code` and `error` and `type`, which are for special purposes better discussed along with their use-cases.

## Types and comparison

Unlike most dynamic languages, Charm takes a hardline attitude to comparison. The operators `==` (for "is equal to") and `!=` (for "isn't equal to") can only compare values of the same type. This will become important later when we talk about nullable types.

## Simple types

#### `int`

The `int` type contains whole numbers which may be either positive or negative.

Integer literals are as you'd expect: `36`, `0`, `-17`, etc. Besides these there are representations of integers in binary (e.g `0b10011` represents the number 19) octal (`0o23` represents 19) and hex (`0x13` represents 19.)

Arithmetic operations on integers are `+`, `-`, `*`, `/`, and `%`. The first three of these require no explanation. 

The `/` operation when applied to integers returns a whole number, e.g. `5 / 2` evaluates to `2`.

The `%` is a remainder operator, e.g. `5 % 2` is `1`. Note that it will return negative results for negative operands, e.g. `-5 % 2` evaluates to `-1`.

There are also the comparison operators `<`, `>`, `<=` and `>=`, which work as you would expect them to.

And of course there are the `==` and `!=` operators, but as these are defined for nearly every type we will take their existence for granted from now on.

#### `float64`

The `float64` type contains decimal numbers: `6.5`, `-9.33`, `3.141592`, etc.

Its operations are `+`, `-`, `*`, `/`, `<`, `>`, `<=` and `>=` all of which work as you'd expect.

Mixing the arithmetic of integers and floating-point numbers will result in an error. We will see how to avoid this in the section on type conversion.

#### `bool`

The `bool` type consists of the boolean constants `true` and `false`. Its operations are `and`, `or`, and `not`:

`and` and `or` are lazily evaluated. So, for example `false and 1 / 0` will return `false` rather than a division by zero error.

There is also a conditional operator. Let's demonstrate it in the REPL:

```
→ 2 + 2 == 3 : "Oops"; 2 + 2 == 4 : "Whew!"; else : "Who even knows?"
Whew!
→
```

We will have a lot more to say about this in later pages.

#### `string`

A string is a sequence of "runes": letters, numbers, or anything else that your computer can use as a symbol.

There are two kinds of string literals. Double quotes, `"like this"`, represent escaped strings with the following escape codes:

| Sequence | Description |
| --- | --- |
| `\\` | Backslash |
| `\t` | Horizontal tab |
| `\n` | Line feed or newline |
| `\r` | Carriage return |
| `\"` | Double quote |

But if we use `` `strings with backticks` `` then these sequences are unescaped.

Strings can be added together with the `+` operator: `"mac" + "hine"` evaluates to `"machine"`.

The `len` function returns the length of a string.

The runes in a string can be indexed, starting at `0`: i.e. `"Charm"[0]` is `"C"` and "Charm"[4] is `"m"`    

A "slice" can be taken out of a string: `"Charm"[1::4]` evaluates to `"har"`

Note that the slice is from-including up-to-and-not-including, as is everything else in Charm.

#### `null`

The `null` type contains one element, `NULL`, and has no operations defined on it except the default `==` and `!=`. (Which are not particular useful, because `NULL` is always equal to itself.)

## Compound types

#### `pair`

The `pair` type is formed using the `::` infix, e.g. `42 :: "foo"`, or `"walrus" :: true`.

Unlike in some other languages, it is not intended that you use this to construct list-like structures out of the `pair` type. Rather it exists to represent things that naturally come in pairs, in particular key-value pairs in maps, field-value pairs in structs, and upper and lower limits of numeric ranges. (You will notice that we used it when string-slicing, above.)

Besides the `::` operator that creates it, the only operation defined on a pair is indexing, the left element having index `0` and the right element having index `1`: e.g. `("walrus"::true)[0]` evaluates to `"walrus"`.

#### `list`

The `list` type consists of an ordered, indexable, nestable collection of values. List literals consist of the elements of the list separated by commas and enclosed in square brackets, e.g. `["a", "b", "c", "d"]` or `[42, true, "bananas"]`, or, since lists can contain lists, `[1, [2, 3], 4]`. An empty list is denoted by `[]`.

A list, like a string, can be indexed and sliced using the same notation, and as with strings the `len` function will return its length. Also, the `in` operator will evaluate whether an element is in a list.

```
→ ["a", "b", "c", "d"][1]
b
→ ["a", "b", "c", "d"][1::3] 
[b, c]
→ len ["a", "b", "c", "d"] 
4
→ "a" in ["a", "b", "c", "d"] 
true 
→
```

Also, like strings, lists can be added together:

```
→ ["a", "b"] + ["c", "d"]
[a, b, c, d]
→ 
```

#### `set`

The `set` type is an unordered, unindexed collection of values: `{1, 2, 3}` or `{42, "walrus"}`. The empty set is denoted by `{}`.

Since a set is unordered, it cannot be indexed or sliced. `len` and `in` work as for lists, as does addition.

#### `map`

A map is a collection of key-value pairs which can be indexed by the keys. Its literals are formed by `map` followed by a tuple of key-value pairs, e.g: `map "foo" :: "bar", 42 :: "walrus"`.

Indexing is done as usual with square brackets:

```
→ (map "foo"::"bar", 42::"walrus")[42]
walrus
→ 
```

An error will be returned if the key is not in the map.

The `len` function returns the number of keys in the map.

The `keys` function returns the keys as a list.

#### `tuple`

The `tuple` type is an ordered, indexable, unnestable collection of values. It is represented by a comma-separated sequence of values, e.g. `1, 2, 3`, which may optionally be enclosed in parentheses: `(1, 2, 3)`. The empty tuple is represented by `()`; for clarity you may wish to write `tuple ()`.

By "unnestable", we mean that for example `((1, (2, 3)), ((4)))` is the same as `1, 2, 3, 4`. 

The `+` operator is not implemented for the `tuple` type, since the fact that they are unnestable means that they can be concatenated simply with commas.

The index and slice operators work for tuples just as for lists, but the length of a tuple is gotten with `arity` and *not* with `len`.

As with all languages that implement tuples, this type is the Cinderella of the type system. It is meant to silently, invisibly pass values to and from functions. If you find yourself doing anything else with it, you should ask yourself why and then use a list instead.

## Abstract types

A concrete type is a type that a value can have. So `int` is the (concrete) type of `42`, and `bool` is the (concrete) type of `true`. By contrast an "abstract type" is a type acting as a filter on what you can put into a variable or pass as a parameter. Right now, let's look at just two kinds of abstract type.

#### `single`

`single` means *any type at all* except a tuple. It includes all the other compound types, lists, sets, maps: anything but a tuple.

#### Nullable twins

Types other than `null` itself have "nullable twins", types such as `int?` which can contain values of type `int` or `null`.

In `examples/widen.com` we have an example of how `single` and nullability can be used to widen the type of variables:

```
var

w single = "lobster"
x int? = 42
y int? = NULL
```

If we try this out in the REPL it work as you'd expect:

```
→ hub run "examples/widen.ch" as "Widen"     
Starting script 'examples/widen.ch' as service 'Widen'.
Widen → w                                    
lobster
Widen → w = true 
ok
Widen → w 
true
Widen → x = NULL 
ok
Widen → y = 100 
ok
Widen → 
```

But note that there are still no *values* of type `single` or type `int?`, as we can also verify in the REPL.

```
Widen → type w 
bool
Widen → type y 
int   
```

It follows that if we want to check if `x` or `y` contains NULL, we can't do this by comparison with `NULL`, because of the rule against comparing values of different types. Instead, we should use `in`:

```
Widen → x in null 
true
Widen → y in null
false 
```

Now let's move on to user-defined types.