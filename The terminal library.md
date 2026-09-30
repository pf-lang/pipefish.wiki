
## Types

### `Keyboard = struct (prompt string) :`

A data structure wrapping a prompt to ask the user for keyboard input.


### `Terminal = struct  :`

A data structure to pass to `post ... to` to say that the destination is the terminial.


## Commands

### `post(x any?) to (s Terminal) :`

Posts the given value to the terminal.


### `get(x ref) from (k Keyboard) :`

Prompts the user for input using `k[prompt]` and then uses the result to populate the
reference variable.


### `get(x ref) from masked (k Keyboard) :`

Prompts the user for input using `k[prompt]`, masking the input for privacy, and then
uses the result to populate the reference variable.




## Notes

*This page is automatically generated from the Pipefish standard library. Any edits made directly to this wiki page will be overwritten the next time the documentation is regenerated.*
