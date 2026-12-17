## Templates and Placeholders

Templates define interfaces that types must satisfy:

```halo
template PersonLike {
    let name: String
    function talk(PersonObject, String) -> String
}
```

### Templates from Bases

Templates can inherit from existing types:

```halo
placeholder Type
template Collection<Type> from List<Type> {
    exclude function add    # Exclude a method from requirements
    # Any excluded members must exist in at least one base
}
```

### Using Templates as Types

```halo
placeholder Type
function sum(collection: Collection<Type>) -> Type {
    let total: Type = zero
    for item in collection { total += item }
    return total
}
```

### Placeholders

Placeholders are generic types, defined immediately before use:

```halo
placeholder Type1, Type2
class DoubleTypeContainer<Type1, Type2> from List<Type1> {
    let attribut: Type2              # Cannot initialize with literal
    let attribut2: Type2 = zero      # Can initialize with zero
}
```
