
## Variables and Constants

### Variable Declaration

Variables are declared using the `let` keyword with explicit type annotations:

```halo
let five: Integer = 5                    # Initialized variable
let five: Integer(5) # it is possible to initialize this way too (mainly for multiple arguments)
let value: Integer                        # Uninitialized variable (accessing triggers error)
```

### Multiple Variable Declaration (Packing/Unpacking)

Halo supports packing and unpacking values similar to Python:

```halo
# Multiple variables from multiple values
let a: Integer, b: Integer = 10, 20

# Unpacking from iterables (generators work too)
let c: Integer, d: Integer, e: List<Integer> = some_big_list
# Mutable collections can be filled if they support the "__append__" operator overload
```

### Constants

Constants are immutable and declared with the `constant` keyword:

```halo
constant TEN: Integer = 10
constant CONSTANT_VALUE: Integer = zero
```
