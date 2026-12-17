## Zero State

Halo's `zero` is unique: it is neither a value nor a type, but a state.

### Concept

`zero` represents the zero-like state of an object:

- `Integer` -> `0`
- `String` -> `""`
- `List` -> `[]`
- Structures -> default attribute values

### Usage

```halo
# Comparing with zero checks for zero-like state
TEN == zero    # false
TEN < zero     # false
TEN > zero     # true
```

Using `zero` on objects without a defined zero state triggers an error.

### Structures and Zero

Structures cannot have methods, so their zero state is defined by:

- Default attributes use their default values
- Non-default attributes use the zero value of their type

For example, `Person` would have the zero state `Person("", 0, "right")`.

### Classes and Zero

Classes can define custom zero behavior:

```halo
class PersonObject from Person {
    function __zero__() -> this {}    # Returns the zero instance
}
```
