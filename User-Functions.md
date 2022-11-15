Vftrace provides a few functions to aid users in producing more useful profiles.
In order to use these functions users need to include the vftrace header in C/C++ or use the vftrace module in Fortran and add the vftrace include path to the compilation:
```C
#include <vftrace.h>
```
```Fortran90
USE vftrace
```
# User Regions
User regions enable users to separate code snippets in their code as if they were in their own callstack,
thus appearing separated in the profile tables.
