In this page we will review some basic data types: `int`, `float64`, `string`, `bool`, and `null`.

## `int`

The `int` type contains whole numbers which may be either positive or negative.

Integer literals are as you'd expect: `36`, `0`, `-17`, etc. Besides these there are representations of integers in binary (e.g `0b10011` represents the number 19) octal (`0o23` represents 19) and hex (`0x13` represents 19.)

Arithmetic operations on integers are `+`, `-`, `*`, `/`, and `%`. The first three of these require no explanation. 

The `/` operation when applied to integers returns a whole number, e.g. `5 / 2` evaluates to `2`.

The `%` is a remainder operator, e.g. `5 % 2` is `1`. Note that it will return negative results for negative operands, e.g. `-5 % 2` evaluates to `-1`.

There are also the comparison operators `<`, `>`, `<=` and `>=`, which work as you would expect them to.

And of course there are the `==` and `!=` operators, as discussed [here](https://github.com/tim-hardcastle/Pipefish/wiki/The-type-system#note-on-equality-and-comparison), but as these are defined for nearly every type we will take their existence for granted from now on.

## `float64`

The `float64` type contains decimal numbers: `6.5`, `-9.33`, `3.141592`, etc.

Its operations are `+`, `-`, `*`, `/`, `<`, `>`, `<=` and `>=` all of which work as you'd expect.

Mixing the arithmetic of integers and floating-point numbers will result in an error. We will see how to avoid this in the [page on type conversion](https://github.com/tim-hardcastle/Pipefish/wiki/Type-conversion-and-reflection).

## `bool`

The `bool` type consists of the boolean constants `true` and `false`. Its operations are `and`, `or`, and `not`:

`and` and `or` are lazily evaluated. So, for example `false and 1 / 0` will return `false` rather than a division by zero error.

There is also a conditional operator. Let's demonstrate it in the REPL:

```
→ 2 + 2 == 3 : "Oops"; 2 + 2 == 4 : "Whew!"; else : "Who even knows?"
Whew!
→
```

We will have a lot more to say about this in later pages.

## `string`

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

The elements of a string can be indexed, starting at `0`: i.e. `"Pipefish"[0]` is `"C"` and "Pipefish"[4] is `"m"`    

A "slice" can be taken out of a string: `"Pipefish"[1::4]` evaluates to `"ipe"`

Note that the slice is from-including up-to-and-not-including, as is everything else in Pipefish.

## `null`

The `null` type contains one element, `NULL`, and has no operations defined on it except the default operations `==` and `!=`. (Which are not particular useful, because `NULL` is always equal to itself.) We'll see what it's good for later: in the meantime it definitely belongs on this page because it is indeed a simple type.
