# Header
| Name                 | Type                     | Description                                                                            |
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
| samples_offset       | long int                 | Offset in this file where the samples start                                            |
| stacks_offset        | long int                 | Offset in this file where the stacklist starts                                         |
| threadtree_offset    | long int                 | Offset in this file where the threadtree starts                                        |
# Stacklist
# Samples
## Events
## Messages
# Thread Tree