## Functions

### Basic Function Definition

```halo
function hello(name: String) -> Boolean {
    if name == "": return false
    print("Hi,", name)
    return true
}
```

### Functions Without Return Values

If a function returns nothing, omit the return type:

```halo
function hello_no_check(name: String) {
    print("Hi,", name)
}
```
