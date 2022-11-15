# Linking Vftrace
Vftrace requires instrumented functions in order to incercept and profile an application.
Compilers typically provide the `-finstrument-functions` flag to do so.
During the linking step the Vftrace-lib path needs to be specified with `-L` and libvftrace needs to be linked with `-lvftrace`.
## Example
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
Note that you need to link `-liberty` if Vftrace was compiled with `libiberty` support.
# Profiling
In order to profile an application linked to Vftrace it is executed in the same way as would be done without Vftrace:
```
./test.x
mpirun -np 4 ./test.x # for MPI-codes 
```
After the program successfully terminated it should have produces a logfile `<executable-name>_all.log`. If this logfile is not present it needs to be checked if vftrace was properly linked to the application. One way is to use `nm`, which lists the symbols present in the binray:
```
$ nm <executable> | grep vftr_
00000000000089d0 T vftr_accumulate_callprofiling
00000000000089e0 T vftr_accumulate_callprofiling_overhead
00000000000089f0 T vftr_add_callprofiles
0000000000008c60 T vftr_add_collated_callprofiles
0000000000008860 T vftr_add_collated_profiles
0000000000008620 T vftr_add_profiles
000000000001fb90 T vftr_apply_perm_collated_stackptr
...
```
The symbols and addresses do not need to match the example given here exactly.
But you should see an extensive list of symbols starting with `vftr_`.
If no `vftr_` symbols are present the linker flag order should be checked.
`-lvftrace` should be at the end of the linker line in order to take precedence during linking.
# The Logfile
By default Vftrace produces a logfile named <executable-name>_all.log, summarizing profiling information across all ranks.
At the very top of the logfile the used Vftrace version, start and end timestamp of your application execution, and a small disclaimer, can be found.
## Summary
The summary gives an overview over your application execution timings.
It's contents depends on the features compiled into vftrace and can look like this:
```
Nr. of MPI ranks:            4
Total runtime:            0.45 s
Application time:         0.45 s
overhead:                 0.00 s
   Function hooks:        0.00 s
   MPI wrappers:          0.00 s
Vftrace used memory:    208.33 KiB
```
* Total runtime: Time in seconds between start and termination of the execution.
* Application time: An estimate by Vftrace, how much time was spend in the application and not in Vftrace related code sections for profiling.
* Overhead: An estimate by Vftrace how much time was spend in Vftrace code sections for profiling. 
* Vftrace used memory: An estimate of how much extra memory vftrace used during profiling.
## Runtime Profile Table
The runtime profile table lists all (instrumented) functions and routines encountered during execution.
 