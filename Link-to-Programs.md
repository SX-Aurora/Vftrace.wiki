Vftrace requires instrumented functions in order to incercept and profile an application.
Compilers typically provide the `-finstrument-functions` flag to do so.
During the linking step the Vftrace-lib path needs to be specified with `-L` and libvftrace needs to be linked with `-lvftrace`.
# Example
```
#include <stdio.h>
int foo() {
   return 2;
}
int bar() {
   return foo();
}
int main(int argc, char** argv) {
   printf("foo=%d bar=%d\n", foo(), bar());
   return 0;
}
```
```
$ gcc –finstrument-functions –c test.c
$ gcc –o test.x test.o –L<vftrace-install-path>/lib/ -lvftrace
```
Note that you need to link `-liberty` if vftrace was compiled with `libiberty` support.
