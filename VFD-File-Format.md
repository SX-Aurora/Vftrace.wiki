VFD-Files are written in a binary format,
which can be converted into human readable form by [[Tools#vftrace_vfd_dump]]
Here is a full documentation of the format.

# Header
The header stores general information about the profiling run
and information necessary to parse the rest of the vfdfile.
They are in order:
| Name                 | Type (C-types)           | Description                                                                            |
|----------------------|--------------------------|----------------------------------------------------------------------------------------|
| vfd_version          | int                      | VFD format version                                                                     |
| package_string_len   | int                      | Length of the package_string (including null terminator)                               |
| package_string       | char[package_string_len] | Autotools config string containing the package name and version (e.g. "Vftrace 2.0.0") |
| datestr_len          | int                      | Length of the date strings (including null terminator)                                 |
| datestr_start        | char[datestr_len]        | Unix date-string of program start                                                      |
| datestr_end          | char[datestr_len]        | Unix date-string of program termination                                                |
| interval             | long long                | Samplig interval in micro-seconds                                                      |
| nprocesses           | int                      | Number of processes                                                                    |
| processID            | int                      | Process of this sampling file                                                          |
| nthreads             | int                      | Number of threads                                                                      |
| runtime              | double                   | Program runtime in seconds                                                             |
| function_samplecount | unsigned int             | Number of function samples                                                             |
| message_samplecount  | unsigned int             | Number of messages                                                                     |
| nstacks              | unsigned int             | Number of stacks                                                                       |
| n_hw_counters        | unsigned int             | Number of hardware counters                                                            |
| n_hw_observables     | unsigned int             | Number of hardware observables                                                         |
| samples_offset       | long int                 | Offset in this file where the samples start                                            |
| stacks_offset        | long int                 | Offset in this file where the stacklist starts                                         |
| threadtree_offset    | long int                 | Offset in this file where the threadtree starts                                        |
| hwprof_offset        | long int                 | Offset in this file where strings describing hardware counters and observables start   |
# Stacklist
The stacklist starts `stacks_offset` bytes of the file.
Each stack consists of four values.
The first is the local stack ID,
which is given by the position in the list. 
The other three are read in
| Name    | Type (C-types) | Description                                                            |
|---------|----------------|------------------------------------------------------------------------|
| caller  | int            | The local stackID of the caller of this stack. (Stack 0 has caller -1) |
| namelen | int            | The length of the function name (including null terminator)            |
| name    | char[namelen]  | name of the function                                                   |

# Samples
The list of samples starts at `samples_offset` bytes of the file.
Currently there are two kinds of samples with their.
Every sample starts with an identifier that decides on the sample kind.
| Name        | Type (C-types)  | Description                                                            |
|-------------|-----------------|------------------------------------------------------------------------|
| sample_kind | enum            | function_entry = 0, function_exit = 1, message = 2                     |

## Function
In addition to the `sample_kind` a function event always has two more values to it:
| Name           | Type (C-types)  | Description                                                |
|----------------|-----------------|------------------------------------------------------------|
| stackID        | int             | local stack ID of the entered/exited function              |
| timestamp_nsec | long long       | Timestamp of the event in nano-seconds since program start |

If hardware sampling is active, there will be additional values. Their number equals the value of <code>n_hw_counters</code> specified in the header.
| Name           | Type (C-types)  | Description                                                |
|----------------|-----------------|------------------------------------------------------------|
| hw_counter     | long long       | raw hardware counter                                       |
## Messages
In addition to the `sample_kind` a message has several more values to it:
| Name              | Type (C-types) | Description                                                            |
|-------------------|----------------|------------------------------------------------------------------------|
| message_direction | enum           | direction of message. send = 0, received = 1                           |
| rank              | int            | rank the message was send to / received from                           |
| type_idx          | int            | index of the messaged data type (see `src/mpi/utils/mpi_util_types.c`) |
| count             | int            | number of type repetitions in message                                  |
| type_size         | int            | size of the messaged data type in bytes                                |
| tag               | int            | tag that was given to the message. If no tag was given it is -1        |
| tstart            | long long      | starting timestamp in nano-seconds since program start                 |
| tend              | long long      | ending timestamp in nano-seconds sice program start                    |
| stackID           | int            | local stackID from which the message was issued                        |
| threadID          | int            | threadID that issued the message                                       |

# Thread Tree
The thread tree encodes the thread structure during the profiling run.
It starts at `threadtree_offset` bytes in the file.
It is a list of `nthreads` `int` values.
A threads ID is it's position in the list and the values are the parents thread ID.
The complete threadtree (level, number of child threads, ...) can be constructed from this information.

# Hardware Profiling
This section contains information about hardware profiling: The names of the counters and observables, as well as the symbols and formulas associated with them.
The first section appears <code>n_hw_counter</code> times (see header) and contains the following data
| Name              | Type (C-types) | Description                                                            |
|-------------------|----------------|------------------------------------------------------------------------|
| namelen           | int            | Th length of the subsequent hardware counter name.                     |
| hwc_name          | char[namelen]  | The name of the hardware counter.                                      | 
| symlen            | int            | The length of the subsequent symbol name.                              |
| symbol            | char[symlen]   | The symbol associated to the hardware counter.                         |

The next section appears <code>n_hw_observables</code> times (see header) and contains the following data
| Name              | Type (C-types) | Description                                                            |
|-------------------|----------------|------------------------------------------------------------------------|
| namelen           | int            | Th length of the subsequent hardware observable name.                  |
| obs_name          | char[namelen]  | The name of the observable.                                            |
| formlen           | int            | The length of the subsequent formula expression.                       |
| formula           | char[formlen]  | The formula to compute the observable.                                 |
| unitlen           | int            | The length of the subsequent unit string. If zero, no unit follows.    |
| unit              | char[unit]     | The unit associated with the observable                                |