## Classes

Classes extend structures with methods and access control:

```halo
class PersonObject from Person {
    let health_points: Integer              # Implicit public
    private let max_health_points: Integer  # Private attribute

    function __new__(max_health_points: Integer) {
        this                    # Current class (child if called from child)
        this.super              # Combined parent class (following priority)
        self                    # Current object
        self.super              # Parent class with current object as self

        self.max_health_points = max_health_points
        self.health_points = self.max_health_points
    }

    function __null__() -> this {}          # zero instance constructor

    function talk(target: PersonObject, message: String) -> String {
        return target.name + ", " + message
    }
}
```
