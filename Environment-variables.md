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



