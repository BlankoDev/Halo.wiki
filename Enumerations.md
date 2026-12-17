## Enumerations

Enumerations are integer-based: `Integer32` by default and `Integer64` if needed.

```halo
enumeration Positions2D {
    UP = 1, DOWN,        # DOWN = 2
    LEFT, RIGHT,         # LEFT = 3, RIGHT = 4
    NONE = 0             # Custom value (order not required)
    # Next value would be 5 (next available after 0)
}
```

### Enumeration Inheritance

```halo
enumeration Positions3D from Positions2D {
    FORWARD, BACKWARD    # FORWARD = 5, BACKWARD = 6
}
```

### Enumerations as Integers

Enumerations can be used where integers are expected:

```halo
function move(direction: Positions3D, amount: Float) {
    # direction is treated as Integer
}
```
