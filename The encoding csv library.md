
## Functions

### `encode(L list) -> string / error :`

Encodes a list into a CSV string, returning an error if the elements of the list aren't
all of type `string`.


### `decode(s string) -> list / error :`

Decodes a CSV string into a `list`, returning an `error` if the input is not in fact a
well-formed CSV string.




## Notes

*This page is automatically generated from the Pipefish standard library. Any edits made directly to this wiki page will be overwritten the next time the documentation is regenerated.*
