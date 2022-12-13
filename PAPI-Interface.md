Vftrace incorporates the [PAPI](https://icl.utk.edu/papi/) interface, which allows to read out hardware counters on many x86 platforms. 

# Compiling Vftrace
Add the `--with-papi` argument to your configure call. The argument is the PAPI installation directory, where Vftrace expects an include directory with `papi.h` and a `lib` directory with `libpapi.so` in it. 

# Available PAPI events

Hardware counters are specific to individual CPUs and might differ between different platforms. Moreover, which counters you can access also depends on the permissions you have and the settings of the operating system.
To see which counters are available via the PAPI interface, use `papi_native_avail`. This displays a list of hardware counters and their PAPI name, e.g.
```