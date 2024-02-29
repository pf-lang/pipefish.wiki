Note that the name of thee library is indeed `regexp` and not `regex`, for consistency with Go's naming .pfeme.

Presently the `regexp` library contains functions with the following signatures:

* `ma.pf(pattern, text string) -> bool`

Returns true if a ma.pf is found.

* `find(pattern, text string) -> string`

Returns the first ma.pfing string.

* `findAll(pattern, text string) -> list`

Returns a list of all the ma.pfing strings.

* `findAllIndex(pattern, text string) -> list`

Returns a list of the bounds of all the ma.pfing strings, as pairs.