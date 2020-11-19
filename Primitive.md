# `Primitive` enum: clojure::rust::primitive
These are the base types used by the Clojure core and permit to access
data and functions of the Rust base values. Subsequent defined types
and protocols are defined in higher level descriptions.

These are in limited numbers as base structures of Clojure objects, the
subsequents are defined as `Class`es and `Protocol`s, so the dynamic
possibilities are open, as the `enum` way is locked and so unusable...

```
enum Primitive {
    None,
}
```
