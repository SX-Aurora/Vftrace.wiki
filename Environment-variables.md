This is a list of Vftrace's environment variables and their explanation. In the brackets behind the name is the expected data type of its value.

**Note:** For boolean variables, the following options are possible: 1/0, YES/NO, yes/no, ON/OFF, on/off.

## VFTR_ACCURATE_PROFILE (boolean)
Instead at each sample time, given by `VFTR_SAMPLETIME`, a VFD sample is taken at each function entry and exit. The value of `VFTR_SAMPLETIME` is ignored. Note that this can lead to significant runtime overhead and very large VFD files. **Default:** off

## VFTR_BUFSIZE (integer)
The buffer size for VFD files in MiB. **Default:** 8

## VFTR_DETAIL_UNTIL_CUM_CYCLES (real)
In the default setup of `VFTR_SORT_PROFILE_TABLE`, functions are sorted according to their exclusive time. The cumulative sum of these times is also displayed as a percentage of the total runtime in the column `%cum`. This environment variable specifies up to which value of `%cum` functions are displayed in the profile table and allows the truncate the output for a better overview. Its value can be a decimal number between 0.0 and 100.0. If `VFTR_PROF_TRUNCATE=no` is specified, this environment variable is ignored. **Default:** 90.0

## VFTR_EXCLUDE (regular expression)
The functions specified by this variable are not profiled. To put it simple, they are basically invisible for the stack tree. However, this also means that the reconstructed stack trees might not possess the desired amount of accuracy. If you want to exclude functions in order to prevent large overhead times, we instead advice to not instrument them.

## VFTR_LOGFILE_ALL_RANKS (boolean)
If set, a logfile is created for all MPI ranks, not just rank 0. **Default:** off

## VFTR_LOGFILE_BASENAME (string)
The basename of the ASCII log files (`.log`) and profiling data files (`.vfd`). The full name of a profiling data file is `<basename>_<mpirank>.vfd` and for a logfile `<basename>_<mpirank>.log`. **Default:** The executable name.

## VFTR_MPI_LOG (boolean)
Switches on the profiling of MPI information. If not set, when an MPI function is encountered, it is just treated as any other function. If set, more information is gathered, e.g. the amount of data send or sender/receiver pairs. This increases the runtime overhead, although usually not significantly for the most common MPI functions. **Default:** off

## VFTR_MPI_SHOW_SYNC_TIME (boolean)
Switches on the estimation of synchronization times for blocking collective MPI communication. The included patterns are: Allgather(v), Allreduce, Altoall(v/w), Exscan, Gather(v), Reduce, Scan and Scatter(v). The estimation of the synchronization time is achieved by the inclusion of artifical barriers in each of these functions, and the synchronrization time is measured as the it takes until all other processes have arrived at this barrier. This is done in a separate auxiliary function with the name `MPI_<mpi-function-name>_sync`, which also appears in the profile list. 
This option requires `VFTR_MPI_LOG` to be set. **Default:** off

## VFTR_OFF (boolean)
This environment disables Vftrace entirely. The function hooks are still entered, but immediately exited again. **Default: ** off

## VFTR_OUT_DIRECTORY (string)
The output directory for the profiling data files (`.vfd`) and log files (`.log`). **Default: ** Current working directory

## VFTR_PRECISE (regex)
Like `VFTR_ACCURATE_PROFILE`, this environment variable enables sampling at each function entry and exit, but only for the functions given by the regular expression.

## VFTR_PROF_TRUNCATE (boolean)
Setting this environment variable to `true` makes Vftrace truncate the runtime profile at the cumulative time given by `VFTR_DETAIL_UNTIL_CUM_CYCLES`. When switched off, every function stack with at least one call is included in the profile. **Default: ** on

## VFTR_REGIONS_PRECISE (boolean)
Like `VFTR_ACCURATE_PROFILE`, this environment variable enables sampling at each and exit, but only for user-defined regions given by `vftrace_region_end` and `vftrace_region_begin`. **Default: ** on

## VFTR_RUNTIME_PROFILE_FUNCS (regex)
A regular expression for function names which should be watched during program execution. For every specified function, a profile and stack list will be printed open each function entry and exit.

## VFTR_SAMPLETIME (real)
Sets the minimum time in seconds to pass between the write-out into vfd Files. At each function entry and exit, it is checked whether this time has been passed since the last time a sample has been written. Setting its value to zero equals a precise measurement. Setting it to a very large value effectively switches off sampling. **Default: ** 0.005 (5 Milliseconds) 


