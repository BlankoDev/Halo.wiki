## Imports

### Library Imports

```halo
import lib                          # Import library (access via lib.something)
import function from lib            # Import specific function
```

### External C/C++ Libraries

```halo
import external <lib.h>             # Import C/C++ library
import function from external <lib.h>  # Import specific function
```

External libraries must use the C ABI and provide a C or C++ header file (`.hlh` for a Halo header).
