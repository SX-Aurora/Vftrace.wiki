The first time a the function entry hook `__cyg_profile_func_enter` is
called vftrace is initialized by calling `vftr_initialize`.

# Read Configuration
The first action is obtaining the runtime controlling parameters (see [[Runtime Control]]) in `vftr_read_config`.
Before any outside information is obtained the default values are created by `vftr_set_config_default`. 
This way the config parser can overwrite only supplied values and does not need to fill in missing parameters.
Parsing of the config file is done with the external
[cJSON](https://github.com/DaveGamble/cJSON)
library.
The `vftr_parse_config` function extracts the options from the JSON tree and overwrites the default values where necessary.
Next the whole JSON tree is scanned by `vftr_config_advisor` and each element is compared to a preset list of valid options.
This is done by computing the levenshtein distance (a form of lexicographical similarity metric) from the JSON entry and all list entries.
If no list entry matches the JSON entry the list entry with the smallest levenshtein distance is suggested to the user as a replacement.
The element with the smallest distance.
If the config was parsed without issues and vftrace is active the configuration values are checked for validity and consistency.
`vftr_config_assert` expands every range list,
compiles every regex,
checks given paths for existence and permissions,
and column_sort strings for validity.
If new options are introduced they must be implementend thoroughly in the following locations:
* `src/configuration_types.h`: The option must be part of the `config_t` type.
* `src/configuration_defaults.c`: A function returning the default value of the option must exist and used to assign the default value to the option in `config_t`.
* `src/configuration_parse.c`: The option must be parsed and if given the default value must be overwritten.
* `src/configuration_advisor.c`: The option must be included in the advisor, either by adding it to the appropriate string list, or by adding a new section advisor function.
* `src/configuration_assert.c`: A function asserting the value of the option must be implemented and executed.
* `src/configuration_print.c`: The option must be added to the printing routines in order to appear in the config_tools and the used-config section in the logfiles.
* `src/vftrace_state.c`: The option must be included in the size estimation of the vftrace state.
* `test/config/`: The option must be (if suitable) checked by a unit test.
* `test/config/ref_output/defaults.out`: The option an it's default value must be added to the reference output of the default-config test.
* [[Runtime-Control#Config File]]: The option must be documented and explained in the wiki.
* `share_src/man/man1/vftrace.1`: The option must be documented and explained in the man-page.

# Read Symboltable
# Setup Sampling Files
# MPI-Init
# Preparing Finalization
`atexit(vftr_finalize);`