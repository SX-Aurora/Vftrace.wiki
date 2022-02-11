This is a list of Vftrace's environment variables and their explanation. In the brackets behind the name is the expected data type of its value.

**Note:** For boolean variables, the following options are possible: 1/0, YES/NO, yes/no, ON/OFF, on/off.

## VFTR_ACCURATE_PROFILE (boolean)
Instead at each sample time, given by `VFTR_SAMPLETIME`, a VFD sample is taken at each function entry and exit. The value of `VFTR_SAMPLETIME` is ignored. Note that this can lead to significant runtime overhead and very large VFD files. **Default:** off

## VFTR_BUFSIZE (integer)
The buffer size for VFD files in MiB. **Default: ** 8

## VFTR_CREATE_HTML
Creates the browser view of stack trees and profile tables. **Default: **off

## VFTR_DETAIL_UNTIL_CUM_CYCLES (real)
In the default setup of `VFTR_SORT_PROFILE_TABLE`, functions are sorted according to their exclusive time. The cumulative sum of these times is also displayed as a percentage of the total runtime in the column `%cum`. This environment variable specifies up to which value of `%cum` functions are displayed in the profile table and allows the truncate the output for a better overview. Its value can be a decimal number between 0.0 and 100.0. If `VFTR_PROF_TRUNCATE=no` is specified, this environment variable is ignored. **Default:** 90.0


## VFTR_LOGFILE_FOR_RANKS (boolean)
Specifies the ranks for which a logfile is created. It is a string value, so the content needs to be put in quotes (""). Possible values are
`"all"` (logfiles for all ranks), `"X-Y"` (logfiles for all ranks between X and Y) and `"X"` (logfile only for rank X).
 **Default:** "0" 

## VFTR_LOGFILE_BASENAME (string)
The basename of the ASCII log files (`.log`) and profiling data files (`.vfd`). The full name of a profiling data file is `<basename>_<mpirank>.vfd` and for a logfile `<basename>_<mpirank>.log`. **Default:** The executable name.

## VFTR_MPI_LOG (boolean)
Switches on the profiling of MPI information. If not set, when an MPI function is encountered, it is just treated as any other function. If set, more information is gathered, e.g. the amount of data send or sender/receiver pairs. This increases the runtime overhead, although usually not significantly for the most common MPI functions. **Default:** off

## VFTR_MPI_SHOW_SYNC_TIME (boolean)
Switches on the estimation of synchronization times for blocking collective MPI communication. The included patterns are: Allgather(v), Allreduce, Altoall(v/w), Exscan, Gather(v), Reduce, Scan and Scatter(v). The estimation of the synchronization time is achieved by the inclusion of artifical barriers in each of these functions, and the synchronrization time is measured as the it takes until all other processes have arrived at this barrier. This is done in a separate auxiliary function with the name `MPI_<mpi-function-name>_sync`, which also appears in the profile list. 
This option requires `VFTR_MPI_LOG` to be set. **Default:** off

## VFTR_MPI_SUMMARY_FOR_RANKS (string)
With this option, you can print a detailed overview table of MPI run times and imbalances for each function stack. The columns of the table contain the average time spent in the stack element, the mininum and maximum time (with corresponding ranks), as well as the imbalance. The table is located after the profile table. 
The option takes as argument a list of MPI ranks for which a summary should be created. For example, `VFTR_MPI_SUMMARY_FOR_RANKS="0"`
creates a summary only for the root rank, wheres `"all"` leads to log files for every rank. Other examples are `"1,3,5"` for profiles for ranks 1, 3 and 5, or `"4-8"` for all ranks with indices between 4 and 8.
Note that the option is incompatible with `VFTR_PRINT_STACK_PROFILE` and `VFTR_MPI_SHOW_SYNC_TIME`. If one of them is set, `VFTR_MPI_SUMMARY_FOR_RANKS` is ignored
The default sorting variable for the MPI table is the average time, which is different from the profile table.
**Default: **off


## VFTR_SHOW_STARTUP (boolean)
Shows a short startup message for when the traced program is started containing the vftrace version number and bug-report contact info. **Default:** off

## VFTR_NO_MEMTRACE (boolean)
If this option is set, all calls to `vftrace_allocate` and `vftrace_deallocate` are immediately bounced back, effectively switching off memory profiling. This can e.g. be used to measure the overhead induced by manual memory instrumentation. If no manual memory instrumentation is used at all, this option is ignored. **Default:** off

## VFTR_OFF (boolean)
This environment disables Vftrace entirely. The function hooks are still entered, but immediately exited again. **Default:** off

## VFTR_OUT_DIRECTORY (string)
The output directory for the profiling data files (`.vfd`) and log files (`.log`). **Default:** Current working directory

## VFTR_PRECISE (regex)
Like `VFTR_ACCURATE_PROFILE`, this environment variable enables sampling at each function entry and exit, but only for the functions given by the regular expression.

## VFTR_PRINT_ENVIRONMENT (boolean)
Print all Vftrace environment variables and their value at the end of the log file. **Default:** Off

## VFTR_PRINT_STACK_PROFILE (regex)
The regular expression in this environment variable specifies function names for which a detailed MPI summary and stack overview should be printed. In the stack overview, each individual stack which leads to the function name is displayed, in a call-tree structure, with information about run times. The MPI summary table shows information about the average, minimal and maximal time for each rank. This is particularly useful when all MPI functions are traced using `VFTR_PRINT_STACK_PROFILE="MPI\_*|mpi\_*"`. The output is located in the log file, after the profile table.

## VFTR_PRINT_STACKS_FOR (string)
This environment variable specifies MPI ranks for which stack information should be printed, additionally to rank 0. It is a comma-separated list of rank indices or tuples `<group_base>:<group_size>`. The latter case signifies that stack information should be printed for all ranks in the interval `[group_base, group_base + group_size]`. For example, `VFTR_PRINT_STACKS_FOR=1,4:10` switches on the inclusion of rank 1 and all ranks between 4 and 13 in the stack information.

## VFTR_PROF_TRUNCATE (boolean)
Setting this environment variable to `true` makes Vftrace truncate the runtime profile at the cumulative time given by `VFTR_DETAIL_UNTIL_CUM_CYCLES`. When switched off, every function stack with at least one call is included in the profile. **Default:** on

## VFTR_REGIONS_PRECISE (boolean)
Like `VFTR_ACCURATE_PROFILE`, this environment variable enables sampling at each and exit, but only for user-defined regions given by `vftrace_region_end` and `vftrace_region_begin`. **Default:** on

## VFTR_RUNTIME_PROFILE_FUNCS (regex)
A regular expression for function names which should be watched during program execution. For every specified function, a profile and stack list will be printed open each function entry and exit.

## VFTR_SAMPLETIME (real)
Sets the minimum time in seconds to pass between the write-out into vfd Files. At each function entry and exit, it is checked whether this time has been passed since the last time a sample has been written. Setting its value to zero equals a precise measurement. Setting it to a very large value effectively switches off sampling. **Default:** 0.005 (5 Milliseconds) 

## VFTR_SAMPLING (boolean)
Enables the creation of vfd runtime profiles. **Default:** off

## VFTR_SCENARIO_FILE (string)
The full path to the scenario file. Setting this environment variable automatically activates the hardware counter profiling.

## VFTR_SHOW_FUNCTION_OVERHEAD (boolean)
Displays, for each function in the profile table, the overhead time, its relative part of the total overhead time, and the ratio of overhead to exclusive time. The output can be sorted with `VFTR_SORT_PROFILE_TABLE=OVERHEAD(_RELATIVE)`, where `_RELATIVE` refers to the ratio to the exclusive time. **Default:** off

## VFTR_SIGNALS_OFF (boolean)
This setting tells Vftrace to intercept signal calls such as `SIGSEV` or `SIGTERM`. In that case, Vftrace will try to wrap up any leftover tasks, such as the creation of vfd files. **This option is currently not supported.**

## VFTR_SORT_PROFILE_TABLE (string)
Specifies how the profile table is sorted. Possible values are `TIME_EXCL` (exclusive time), `TIME_INCL` (inclusive time), `CALLS` (number of calls), `STACK_ID`, `OVERHEAD`, `OVERHEAD_RELATIVE` and `NONE`. **Default:** `TIME_EXCL`

## VFTR_STOPTIME (integer)
The maximum runtime of the application in seconds. If exceeded, the profiled application is automatically aborted. This can prevent unintended large overhead or output files. **Default:** 604800 (1 week)

## VFTR_STRIP_MODULE_NAMES (boolean)
The symbol names for subroutines and functions defined in Fortran modules can be put together from the module name and the function name, with a delimiter like `_MP_`. When this variable is set, the module name is split off from the funtion name, leading to more compact output. Note that this way, it is not possible to distinguish symbols with identical function names, apart from their stack ID. Note that the aforementioned delimiter is an example, and is up to the compiler. Vftrace has a list of known delimiters, but it probably does not cover all delimiters in existence. **Default:** off
