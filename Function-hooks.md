# Intercepting Function Calls
Most compilers (e.g. gcc, icc, ncc, clang) support a feature called function instrumentation (activated by `-finstrument-functions`), where a call to a so called function hook is inserted into the assembled source code before the actual call is executed:
```C
int foo() {
   return 0;
}
int main() {
   return foo();
}
```
```bash
$ gcc -S
...
movl    $0, %eax
call    foo
popq    %rbp
...
```
```bash
$ gcc -S -finstrument-functions
...
call    _cyg_profile_func_enter@PLT
movl    $0, %eax
call    foo 
...
call    __cyg_profile_func_exit@PLT
popq    %rbp
...
```
By defining the called hook-functions (`__cyg_profile_func_enter` and `__cyg_profile_func_exit`) the code execution can be followed:
```C
// hooks.c
#include <stdio.h>
void __cyg_profile_func_enter(void *this_fn, void *call_site) {
  printf("ENTER: %p, from %p\n", this_fn, call_site);
}
void __cyg_profile_func_exit(void *this_fn, void *call_site) {
  printf("EXIT:  %p, from %p\n", this_fn, call_site);
}
```
```C
// test.c
#include <stdio.h>
int foo() {return 2;}
int bar() {return 1;}
int main() {
  printf("foo=%d bar=%d\n", foo(), bar());
}
```
```bash
$ gcc -c                        hooks.c
$ gcc -c -finstrument-functions test.c
$ gcc -o test.x test.o hooks.o
$ ./test.x
ENTER: 0x55fdde7b31cb, from 0x7f95ebaf50b3   # Calling main
ENTER: 0x55fdde7b318a, from 0x55fdde7b31fc   # Calling foo
EXIT:  0x55fdde7b318a, from 0x55fdde7b31fc   # Return from foo
ENTER: 0x55fdde7b3149, from 0x55fdde7b3208   # Calling bar
EXIT:  0x55fdde7b3149, from 0x55fdde7b3208   # Return from bar
foo=2 bar=1
EXIT:  0x55fdde7b31cb, from 0x7f95ebaf50b3   # Return from main
```


```C
void __cyg_profile_func_enter (void *, void *) __attribute__((no_instrument_function));
void __cyg_profile_func_exit (void *, void *) __attribute__((no_instrument_function));

void __cyg_profile_func_enter (void *func, void *caller) {
  printf ("ENTER\n");
}

void __cyg_profile_func_exit (void *func, void *caller) {
  printf ("EXIT\n");
}

int func_1 (int x) {
  return  x * x ;
}

int main (int argc, char *argv[]) {
  printf ("Check 1\n");
  int foo = func_1(1);
  printf ("Check 2: %d\n", foo); // Print foo to prevent it from being optimized away
}
```

Note that the `__attribute__((no_instrument_function))` specification is necessary, otherwise `__cyg_profile_function` would profile itself and enter an infinite recursion. Running this code yields:

```ENTER
Check 1
ENTER
EXIT
Check 2: 1
EXIT
```

The first `ENTER` is observed before the first `printf` because also `main` is instrumented. You can also check a disassembly to see the functionality:

```00000000004005ed <__cyg_profile_func_enter>:
[...]
  400602:       e8 b9 fe ff ff          callq  4004c0 <puts@plt>
  400607:       c9                      leaveq
  400608:       c3                      retq

0000000000400609 <__cyg_profile_func_exit>:
[...]
  40061e:       e8 9d fe ff ff          callq  4004c0 <puts@plt>
  400623:       c9                      leaveq
  400624:       c3                      retq

0000000000400625 <func_1>:
[...]
  40063d:       e8 ab ff ff ff          callq  4005eFrom	Subject	Received	Size	Categories	
Schäfer Sophia	AW: VE-Compiler error	15:47	29 KB		d <__cyg_profile_func_enter>
[...]
  400657:       e8 ad ff ff ff          callq  400609 <__cyg_profile_func_exit>
[...]
  400664:       c3                      retq
```

# Function hooks in Vftrace
Vftrace does all its work inside the function hooks (except for the initial calls to external functions like `vftr_region_begin`). `cyg_profile_func_enter` and `cyg_profile_func_exit` are implemented in `vftr_hooks.c` and call `vftr_function_entry` and `vftr_function_exit`, respectively.

