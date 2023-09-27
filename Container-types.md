In this page we will discuss the predefined compound types, `pair`, `list`, `set`, `map`, and `tuple`.

## `pair`

The `pair` type is formed using the `::` infix, e.g. `42 :: "foo"`, or `"walrus" :: true`.

Unlike in some other languages, it is not intended that you use this to construct list-like structures out of the `pair` type. Rather it exists to represent things that naturally come in pairs, in particular key-value pairs in maps, field-value pairs in structs, and upper and lower limits of numeric ranges.

Besides the `::` operator that creates it, the only operation defined on a pair is indexing, the left element having index `0` and the right element having index `1`: e.g. `("walrus"::true)[0]` evaluates to `"walrus"`.

## `list`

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

## `set`

The `set` type is an unordered, unindexed collection of values: `{1, 2, 3}` or `{42, "walrus"}`. The empty set is denoted by `{}`.

Since a set is unordered, it cannot be indexed or sliced. `len` and `in` work as for lists, as does addition.

## `map`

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

## `tuple`

The `tuple` type is an ordered, indexable, unnestable collection of values. It is represented by a comma-separated sequence of values, e.g. `1, 2, 3`, which may optionally be enclosed in parentheses: `(1, 2, 3)`. The empty tuple is represented by `()`; for clarity you may wish to write `tuple ()`.

By "unnestable", we mean that for example `((1, (2, 3)), ((4)))` is the same as `1, 2, 3, 4`. 

The `+` operator is not implemented for the `tuple` type, since the fact that tuples are unnestable means that they can be concatenated simply with commas.

The index and slice operators work for tuples just as for lists, but the length of a tuple is gotten with `arity` and *not* with `len`.

As with all languages that implement tuples, this type is the Cinderella of the type system. It is meant to silently, invisibly pass values to and from functions. If you find yourself doing anything else with it, you should ask yourself why and then use a list instead.

## `with`

In Charm, all values are immutable. You cannot change the nth item of a list or tuple, or add a key to a map or change the value associated with an existing key. Instead, you can ask Charm for a copy of the list/map/tuple with an element or elements changed. Let's demonstrate in the REPL.

```
→ ["a", "b", "c", ["d", "e"]] with 1::"x"         
[a, x, c, [d, e]]
→ ["a", "b", "c", ["d", "e"]] with 1::"x", 2::"y" 
[a, x, y, [d, e]]
→ 
```

Or by using a list of indexes, you can change an element of an element, etc:

```
→ ["a", "b", "c", ["d", "e"]] with [3, 1]::"z"    
[a, b, c, [d, z]]     
→                                                                                  →
```

## `without`

The `without` operator for maps returns a copy of the map with the given key or keys removed. 

```
→ map(1::"a", 2::"b", 3::"c") without 2 
map (1 :: a, 3 :: c)                                                                                                                                                                                                                                                                                          → map(1::"a", 2::"b", 3::"c") without 1, 3 
map (2 :: b)                                                                                                                                                  →
```

An error is returned if the keys aren't in the map.