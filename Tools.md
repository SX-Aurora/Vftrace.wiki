Vftrace comes with a set of tools to
# vftrace_generate_default_config
`vftrace_generate_default_config` writes the default values of all Vftrace configuration options to stdout as as json format, ready to modify and use. In order to use the generated config it needs to be exported with the environment variable `VFTR_CONFIG`. For more information on config files check [[Runtime Control]].
```bash
<vftrace-install-dir>/bin/vftrace_generate_default_config > config.json
export VFTR_CONFIG=config.json
```

# vftrace_check_config
`vftrace_check_config` examines a given config file for
correctness of the JSON format,
spelling of keywords,
and validity of supplied values.
The format checker will try to point out the line in which the JSON parsing failed.
The spell checker informs about unknown keywords and suggests valid ones based on their similarity (Levenshtein distance) to the supplied keyword.
To check the validity of supplied options,
numbers are checked for reasonable values,
paths are checked for existence and permissions,
ranges are expanded and checked for validity,
and regular expressions are parsed and compiled.
It takes the config file as first command line argument.
For more information on config files check [[Runtime Control]].
```bash
<vftrace-install-dir>/bin/vftrace_check_config config.json
```
## Examples
### Correctness of JSON format:
A double comma as object delimiter is prohibited.
```bash
$ <vftrace-install-dir>/bin/vftrace_check_config config.json
Could not parse vftrace config file.
Parsing failed in line 8
...
   "print_config": true,
   "strip_module_names": false,
   "demangle_cxx": false,,                <= Parsing error occoured here   
   "profile_table": {
      "show_table": true,
...
```
### Spelling of Keywords:
`demangle_c++` is not a valid keyword, but close to the actual keyword `demangle_cxx`.
```bash
$ <vftrace-install-dir>/bin/vftrace_check_config config.json
Warning: "demangle_c++" is not a valid vftrace option.
         Did you mean "demangle_cxx"?
```

### Validity of values
`time_excsl` is a misspelled value for the `column` keyword in the `sort_table` section. The config checker informs about valid values.
```bash
$ <vftrace-install-dir>/bin/vftrace_check_config config.json
"time_excsl" is not a valid option for sort_table.column
Valid options are: “time_excl”, “time_incl”, “calls”, “stack_id”, “overhead”, “none”
```
# vftrace_vfd_dump
`vftrace_vfd_dump` converts binary vfd-files into a human readable format.
It takes the vfd-file as command line argument:
```bash
$ <vftrace-install-dir>/bin/vftrace_vfd_dump test_0.vfd
```
`vftrace_vfd_dump` takes several command line options to modify it's output. `--help` will list them.
* `--only_header` prints the vfd-header only.
* `--output=` defines output stream "stdout", or "stderr", or a filename where the output should be written to
* `--show_threadtree` print the tree of threads used to generate the vfd-file.
* `--skip_samples` do not print the samples.
For more information about vfd-files check [[Application Profiling#Sampling]].

# vftrace_diff_profiles
TODO

# self_profiling_analyzer
If vftrace was configured with `--enable-self-profiling` (see [[Download and Compile#Configure Build Directory]]) vftrace will profile itself while profiling an application. The resulting self_profile is a binary file which can be converted to a human readable format using the `self_profiling_analyzer`.
```bash
$ <vftrace-install-dir>/bin/self_profiling_analyzer 123456.self_prof
```