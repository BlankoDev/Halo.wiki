## Generators

Generators produce sequences of values:

```halo
generator fibonacci(max: Integer) -> Integer {
    let a: Integer, b: Integer = 0, 1
    repeat max {
        yield a
        a, b = b, a + b
    }
}
```

The return type indicates the type of yielded values.
