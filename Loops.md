## Loops

### While Loops

```halo
# Standard
while condition {
    # ...
}

# One-line
while condition : action()
```

### Do-While Loops

```halo
# Standard
do {
    # ...
} while condition

# Compact
do action()
while condition
```

### Count Loops

```halo
for i in 10 {
    # Iterates 10 times
}
```

### For-Each Loops

```halo
# Standard
for item in iterator {
    # ...
}

# One-line
for item in iterator : action()
```

### Infinite Loops

```halo
loop {
    # Infinite loop
}
```

### Repeat Loops

```halo
repeat 10 {
    # Repeats 10 times without a counter
}
```

### Loop Control

```halo
continue    # Skip to next iteration
break       # Exit loop
```
