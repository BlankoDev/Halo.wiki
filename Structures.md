## Structures

Structures are data containers without methods:

```halo
structure Person {
    let name: String
    let age: Integer
    let main_hand: String = "right"       # Default value
    static let value: Integer = 20         # Shared across all instances
    static constant VALUE: Integer = 20    # Static and constant
    constant VALUE: Integer = 30           # Implicit static (same as static constant)
}

let some_dude: Person = Person("paule", 30)
# Defaults are optional in constructor; static members are not included
```

### Inheritance

Structures support multiple inheritance with priority order:

```halo
structure Worker from Person, Object {
    let work: String                        # New attributes (before defaults)
    age = 20                                # Override parent default
    value = 25                              # Override parent static
    constant VALUE = 40                     # Override constant
}
```
