## Control Flow

### Conditionals

```halo
# Standard
if condition {
    # ...
}
else if condition {
    # ...
}
else {
    # ...
}

# Compact (one-line)
if condition: action()
else if condition: action()
else: action()
```

### Match Statements

```halo
# Standard
match value {
    case option1 {
        # ...
    }
    case option2 {
        # ...
    }
    default {
        # ...
    }
}

# Compact
match value {
    case option1: action()
    case option2: action()
    default: action()
}
```
