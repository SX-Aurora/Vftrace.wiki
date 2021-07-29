For most applications, the overhead incurred by Vftrace is a few percent. In some situations, the overhead time can dominate the entire run, leading to significant increase in the total run time. Below are examples for these situations and heuristics how to deal with them.

# Function with a huge number of calls
When an instrumented function is called, program execution jumps to the `cyg_profile_func_enter` and `cyg_profile_func_exit` hooks, which is where the Vftrace is invoked. This way, Vftrace generates an overhead. Most functions are long enough so that this overhead makes up a fraction of the function's inclusive time. On the contrary, very small functions, usually consisting of only one line, can be dominated by the overhead. Unfortunately, these are usually also functions which are called a very large number of times. Consider the following example:

```#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>

#define N_ITER_DEFAULT 1000

long long func_1 (long long x) {
  return x;
}

int main (int argc, char *argv[]) {
  long long n_iter = argc > 1 ? atol (argv[1]) : N_ITER_DEFAULT;
  long long sum = 0;
  for (long long  i = 0; i < n_iter; i++) {
     sum += func_1(i);
  }
  printf ("sum: %lld\n", sum);
}
```

Executing the this test code for 10 million iterations with and without Vftrace yields a runtime about 100 times larger for the instrumented case (footnote). This shows that a very unsuspicious code part can spoil an entire profiling run. Vftrace notifies the user if such a region is encountered with a remark in the last column of the profile table:

```Runtime profile, truncated to  98%, sorted by exclusive time :

     Calls  t_excl[s]  t_incl[s]  %abs  %cum  Function  Caller  ID  Remarks
--------------------------------------------------------------------------------------
         1      0.344      2.330  51.4  51.4      main    init   1
  10000000      0.325      1.011  48.5  100.0    func_1    main   2       (1
--------------------------------------------------------------------------------------

Remarks:
1): This function has a large overhead compared to its runtime. It can significantly increase the runtime of the traced program and expand MPI imbalances further.
    If the function is not of interest to you, consider putting __attribute__((no_instrument_function)) in front of its declaration to make it invisible to Vftrace.
```

# Treatment methods
## No instrumentation
When the problematic function has been identified, it can be excluded from the instrumentation using `__attribute__((no_instrument_function))` in front of its declaration. In this case, no function hooks are included in the binary for this function and it is invisible for Vftrace. During program execution, it is therefore included in the inclusive time of the calling function. 

Another strategy is to exclude entire files from instrumentation by not compiling them with the `-finstrument-functions` flag. This might be helpful to single out problematic functions if the overhead is too large to wait for a profile.

## Checking the static library vor vDSO
It has been observed on some systems that the overhead differs significantly between binaries with statically and dynamically linked Vftrace. In the first case, the run time might be even more inflated by calls of the C library function `clock_gettime`, which is used in Vftrace to get the timestamps of function entry and exit (and is therefore called twice for each hook). The reason why the dynamic library is faster is vDSO [https://berthub.eu/articles/posts/on-linux-vdso-and-clockgettime/], which allows for accelerated system calls. Earlier versions of libc (e.g. 2.17 on CentOS 7.8) do not support this feature for static libraries, whereas newer version do. To check if a static Vftrace library does not use vDSO, you can perform an strace of a test program which links that library:

```strace ./test.x 2>&1 1 | grep clock_gettime```

Make sure that `test.x` does not invoke `clock_gettime` anywhere else in the program. Then, if it uses a static Vftrace library without vDSO you see instances of `clock_get_runtime` appear. If not, i.e. if vDSO is active, you see nothing. 
If vDSO is not active, you could try out a newer version of libc. This is in most cases not feasible, so it is suggested to use dynamic linking instead.

**Comment for SX Aurora:** The check above reveals instances of `clock_gettime`, yet there is no significant difference between the static and dynamic binary. 

## Function inlining
**SX Aurora:** Instrumented functions can be inlined. You can check if this the case for a problematic function. If not, try to inline it. This at least reduces the call overhead.

**Intel / Gnu Compilers:** Instrumented functions cannot be inlined.

## Pause / resume
Taking out problematic functions with `vftr_pause` and `vftr_resume` turns out to have an effect on the function overhead, but does not completely remove it, due to the fact that the function hooks are still entered and that also `vftr_pause` and `vftr_resume` generate an overhead. Since this approach implies a code change anyhow, it is recommended to always use `__attribute__((no_instrument_function))` instead.