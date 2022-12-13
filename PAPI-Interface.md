Vftrace incorporates the [PAPI](https://icl.utk.edu/papi/) interface, which allows to read out hardware counters on many x86 platforms. 

# Compiling Vftrace
Add the `--with-papi` argument to your configure call. The argument is the PAPI installation directory, where Vftrace expects an include directory with `papi.h` and a `lib` directory with `libpapi.so` in it. 

# Available PAPI events

Hardware counters are specific to individual CPUs and might differ between different platforms. Moreover, which counters you can access also depends on the permissions you have and the settings of the operating system.
To see which counters are available via the PAPI interface, use `papi_native_avail`. This displays a list of hardware counters and their PAPI name, e.g.
```
[...]
===============================================================================
 Native Events in Component: perf_event
===============================================================================
| ix86arch::UNHALTED_CORE_CYCLES                                               |
|            count core clock cycles whenever the clock signal on the specific |
|            core is running (not halted)                                      |
|     :e=0                                                                     |
|            edge level (may require counter-mask >= 1)                        |
[...]
```
In addition to these "native" events, PAPI has a list of "preset" events. These are hardware counters which are available on most platforms. You can use `papi_avail` to see the list of preset events and which of them are supported on your system:
```
