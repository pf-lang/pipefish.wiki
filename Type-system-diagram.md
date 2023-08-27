Here is a diagram of the type system. It contains a few types we haven't met yet, such as `code` and `func`.

It does *not* show the nullable twin of each standard type, because that would complicate the diagram to little purpose.

```mermaid
graph TD;
    tuple-. by tuple coercion .->single;
    single-->int;
    single-->float64;
    single-->bool;
    single-->string;
    string.-->V1[varchar(n)]
    V1-->V2[varchar(n - 1)]
    V2.-->V3[varchar(0)]
    single-->struct;
    single-->error;
    single-->list;
    single-->pair;
    single-->label;
    single-->set;
    single-->M[map];
    single-->func;
    single-->type;
    single-->code;
    single-->null;
    struct-->X[user-defined structs];
    label-->enum;
    label-->field;
    enum-->Y[user-defined enums];
```