## References and Copies

By default, Halo uses **references** for object assignment. However, there are specific cases where copies are made automatically:

### Reference Assignment (Default)

```halo
let point_value: Point = Point(10, 5)
let ref_value: Point = point_value    # Reference (same object)
```

### Forced Copy

Use the `copy` keyword to force a copy:

```halo
let copy_value: Point = copy point_value
```

### Automatic Copy Scenarios

Halo automatically creates copies in these situations:

1. **Scope elevation** (target variable outlives source):
```halo
let variable1: Integer
{
    let variable2: Integer = 10
    variable1 = variable2    # Copy: variable2 will die before variable1
}
```

2. **Returning local variables**:
```halo
function test() -> Integer {
    let variable: Integer = 10
    return variable    # Returns a copy to avoid stack reference issues
}
```

3. **Assigning zero state**:
```halo
let variable3: Integer = zero    # Copies zero state (constants use reference)
```
