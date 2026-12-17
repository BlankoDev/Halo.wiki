## Code Quality Flags

### `--strict-naming`

Triggers errors for naming convention violations.

### `--force-clean-code`

A stricter mode recommended for executable builds. It triggers errors for:

- Functions longer than 5 lines
- Functions with more than one indentation level
- Classes longer than 80 lines
- Repeated code, including identical or near-identical blocks

### Warning-Only Checks

These checks trigger warnings but not errors by default:

- Repeated code patterns, which suggest extracting a function

```halo
let string_a: String = "hello"
for character: String in string_a : character = to_uppercase(character)

# ... some code ...

let string_b: String = "hello"
for character: String in string_b : character = to_uppercase(character)
```

- Functions sharing argument names and types, which suggest making a class
- Constants sharing a prefix, which suggest making an enumeration

### Version Stability

- Conditions for `--force-clean-code` only change in major versions
- New conditions go through a warning phase first
- Warning-to-error migrations are announced multiple versions in advance
