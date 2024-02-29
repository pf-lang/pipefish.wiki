In this section of the manual we will introduce Charm's type system.

The type system is very simple, and almost entirely flat. There is no inheritance. There are, indeed, no objects: a Charm struct is just an immutable container for data.

There are a number of interesting proposals for adding to the type system, but it will take more use of the language to see if any of these would be worth implementing. In the meantime the following pages are a complete summary:

* [Simple types](https://github.com/tim-hardcastle/Charm/wiki/Simple-types)
* [Container types](https://github.com/tim-hardcastle/Charm/wiki/Container-types)
* [Structs](https://github.com/tim-hardcastle/Charm/wiki/Structs)
* [Enums](https://github.com/tim-hardcastle/Charm/wiki/Enums)
* [Abstract types](https://github.com/tim-hardcastle/Charm/wiki/Abstract-types)
* [Type system diagram](https://github.com/tim-hardcastle/Charm/wiki/Type-system-diagram)
* [Type conversion and reflection](https://github.com/tim-hardcastle/Charm/wiki/Type-conversion-and-reflection)

## Note on equality and comparison

The comparison operators `==` and `!=` are automatically implemented for every Charm type except `func` and `error`.

All comparison in Charm is by-value: structs with identical fields are equal, lists with the same elements in the same order are equal, etc.

It is an error to compare to elements of different types. `"walrus" == 42` gives an error and not `false`.