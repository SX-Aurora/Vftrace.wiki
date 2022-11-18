Vftrace allows for profiling of GPU-accelerated programs using the CUDA or OpenACC.
# CUDA
CUDA calls can be traced using the [CUpti](https://docs.nvidia.com/cuda/cupti/index.html) interface. Within CUpti, callbacks can be registered for various kinds of CUDA API events (cudaMalloc, cudaMemcpy, ...) and CUDA internal events (e.g. kernel launches). When CUDA support is enabled, Vftrace registers callback functions which are identical to the usual function hooks. This way, CUDA functions appear in the function stack together with regular functions. On top of that, a dedicated overview table is appended to the profile table which lists all CUDA functions with their profile values.
## Compiling Vftrace
Add the `--with-cupti` argument to your configure call. The argument is the CUDA installation directory, e.g. `/usr/local/cuda-11.7`. The configure script checks if libcupti is present there and if that library contains the `cuptiSubscribe` symbol. 
## Compiling and running the application
Compile as usual. When using nvcc, use `-Xcompiler -finstrument-functions` to transfer the option to the underlying compiler. When using pgcc, use `-Minstrument`. 
When running the application, the CUpti library path must be included in the `LD_LIBRARY_PATH`.
## Example
# OpenACC
[OpenACC](https://www.openacc.org/sites/default/files/inline-images/Specification/OpenACC.3.0.pdf)