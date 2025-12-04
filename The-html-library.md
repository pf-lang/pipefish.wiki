The `html` library wraps around [Go's standard `html` library](https://pkg.go.dev/html), and apart from the use of `camelCase` works in exactly the same way. So it has functions with the following signatures:

* `escapeString(s string) -> string `
* `unescapeString(s string) -> string `
