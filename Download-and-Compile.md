# Download Vftrace
Vftrace is freely available on [GitHub](https://github.com/SX-Aurora/Vftrace/) and can easily be cloned. Third party tools are included via the submodule system
```
git clone --recursive https://github.com/SX-Aurora/Vftrace.git
```
An already cloned repository without the third party tools can obtain them with
```
git submodule update --init
```
Alternatively you can download a fixed release [here](https://github.com/SX-Aurora/Vftrace/releases).

# Compile Vftrace
Vftrace uses autotools and automake as a build system.
The first step is to prepare the source folder is autoreconf if:
```
$ autoreconf -if
libtoolize: putting auxiliary files in '.'.
libtoolize: copying file './ltmain.sh'
libtoolize: putting macros in AC_CONFIG_MACRO_DIRS, 'm4'.
libtoolize: copying file 'm4/libtool.m4'
libtoolize: copying file 'm4/ltoptions.m4'
libtoolize: copying file 'm4/ltsugar.m4'
libtoolize: copying file 'm4/ltversion.m4'
libtoolize: copying file 'm4/lt~obsolete.m4'
configure.ac:15: installing './ar-lib'
configure.ac:9: installing './compile'
configure.ac:19: installing './config.guess'
configure.ac:19: installing './config.sub'
configure.ac:8: installing './install-sh'
configure.ac:8: installing './missing'
parallel-tests: installing './test-driver'
```
