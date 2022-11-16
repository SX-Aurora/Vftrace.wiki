Vftrace comes with a set of tools to
# vftrace_generate_default_config
`vftrace_generate_default_config` writes the default values of all Vftrace configuration options to stdout as as json format, ready to modify and use. In order to use the generated config it needs to be exported with the environment variable `VFTR_CONFIG`. For more information on config files check [[Runtime Control]].
```bash
<vftrace-install-dir>/bin/vftrace_generate_default_config > config.json
export VFTR_CONFIG=config.json
```

# vftrace_check_config
vf
# vftrace_vfd_dump
# vftrace_diff_profiles
# self_profiling_analyzer

