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
The call/exit of `printf` was not recorded, because it is part of the standard library
and was never instrumented, thus no function hooks exist for this function.
The hooks themselves must not be instrumented in order to avoid infinite recursions.
The addresses passed to the function hooks as arguments can be translated using the [[ELF Header]].

# Function Hooks in Vftrace
The function-hooks in Vftrace are very simple. All they do is call another function defined by a function pointer in the [[Vftrace State] struct.
```C
// cyghooks.c
void __cyg_profile_func_enter(void *func, void *call_site) {
   vftrace.hooks.function_hooks.enter(func, call_site);
}

void __cyg_profile_func_exit(void *func, void *call_site) {
   vftrace.hooks.function_hooks.exit(func, call_site);
}
```
Initially `vftrace.hooks.function_hooks.enter` is set to call `vftr_initialize`.
This ensures that the first action the code executes is [[Initialization]] of the Vftrace profiler.
Within `vftr_initialize` the function pointers are reassigned depending on the users settings.

## Off-Hooks
If the settings turn off Vftrace ([[Runtime Control#Environment Variables]]), the function pointers are both set to two an empty function:
```C
// off_hooks.c
void vftr_function_hook_off(void *func, void *call_site) {
   (void) func;
   (void) call_site;
}
```
Reassigning the function pointers two the off_hooks is the most efficient way to deactivate vftrace.
Otherwise it would require a check if vftrace is active of not each time a function is called or returned from.

## Pre-Hooks
If the settings require not to include a c++-prelude ([[Runtime Control#Environment Variables]]) the function pointers are reassigned to the pre_hooks:
```C
void vftr_pre_hook_function_entry(void *func, void *call_site) {
   uintptr_t func_addr = (uintptr_t) func;
...
 25       // skip everything in the programs execution until
 26       // main is called.
 27       // There are c++ programs that execute a lot of inconsitently
 28       // instrumented code before calling main.
 29       // This skips all this, as it can break vftrace.
 30       if (!strcmp(func_name_cpy, "main")) {
 31          // assign the appropriate function hooks to handle sampling.
 32          vftr_set_enter_func_hook(vftr_function_entry);
 33          vftr_set_exit_func_hook(vftr_function_exit);
 34 
 35          // execute the actual function entry hook.
 36          vftr_function_entry(func, call_site);
 37       }
 38       free(func_name_cpy);
 39    }
 40 }
 41 
 42 void vftr_pre_hook_function_exit(void *func, void *call_site) {
 43    (void) func;
 44    (void) call_site;
 45 }
```