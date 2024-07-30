## Comments and continuations

Comments and continuations are illustrated by the example file `examples/com_con.pf`, given in full below.

```
def

// This is a comment.

// And below, the two types of continuation.

X = "hello " + ..
 .. "world"

Y = 1, 2, 3,
 .. 4, 5, 6
```

Comments are very much what you’re used to from other languages. Continuations must be marked by a `..` at the end of the continued line and a corresponding `..` at the beginning. The allowed exception is that the continued line may end in a comma *where this is syntactic*, in which case the continuation must begin with `..` just the same. The continuations can be placed wherever is most readable: they are exempt from whitespace rules.

## Headwords

We have met four "headwords" so far: `def`, `cmd`, `const`, and `var`. The meaning of a headword is "everything after this until the next headword or the end of file is a `def`/`cmd`/whatever declaration". So after `cmd`, Pipefish expects you to be declaring commands; after `def` you can define functions, constants, and types; and after `var` you can define variables. Besides these three we have met there are `newtype`, `import`, and `external`, which will be discussed later.

While `import` and `external` should normally be used, if at all, only once each and at the top of the script, the other headwords can be used more than once and in any order, as necessary for the clarity of your code. **Note** therefore that when in this manual we talk about for example "the `def` section of the script", we don't necessarily mean one continuous piece of code, but rather everything that falls under the `def` headword considered collectively.