Vftrace allows for profiling of GPU-accelerated programs using the CUDA or OpenACC.
# CUDA
CUDA calls can be traced using the [CUpti](https://docs.nvidia.com/cuda/cupti/index.html) interface. Within CUpti, callbacks can be registered for various kinds of CUDA API events (cudaMalloc, cudaMemcpy, ...) and CUDA internal events (e.g. kernel launches). When CUDA support is enabled, Vftrace registers callback functions which are identical to the usual function hooks. This way, CUDA functions appear in the function stack together with regular functions. On top of that, a dedicated overview table is appended to the profile table which lists all CUDA functions with their profile values.
## Compiling Vftrace
Add the `--with-cupti` argument to your configure call. The argument is the CUDA installation directory, e.g. `/usr/local/cuda-11.7`. The configure script checks if libcupti is present there and if that library contains the `cuptiSubscribe` symbol. 
Linking to CUDA libraries and including their headers leads to many dependencies which are automatically resolved when NVIDIA compilers ([nvc]( https://docs.nvidia.com/hpc-sdk/index.html) or [pgc](https://docs.nvidia.com/hpc-sdk/pgi-compilers/20.1/x86/pgi-install-guide/index.htm)) are used. Not so for GNU or Intel compilers. For this reason, building Vftrace with CUDA capability is only supported for these compilers. Other compilers are vetoed in the configuration step.
Also note that currently CUpti profiling can only be done with a shared Vftrace library.
## Compiling and running the application
Compile as usual. When using nvcc, use `-Xcompiler -finstrument-functions` to transfer the option to the underlying compiler. When using pgcc, use `-Minstrument`. 
When running the application, the CUpti library path must be included in the `LD_LIBRARY_PATH`.
## Example
Consider the following test code, which uploads a field to the GPU, performs a simple action on it (adding one) and copies the result back to the host.
```
/// test.cu
__global__ void add_one(int *inout, int N) {
   int tid = blockDim.x * blockIdx.x + threadIdx.x;
   if (tid >= N) return;
   inout[tid] = inout[tid]++;
}

int main (int argc, char *argv[]) {
   int n_iter = argc > 1 ? atoi(argv[1]) : 1000;
   int N = 1024;
   int *x_h, *x_d;
   x_h = (int*)malloc(N * sizeof(int));
   memset (x_h, 0, N * sizeof(int));
   cudaMalloc((void**)&x_d, N*sizeof(int));
   cudaMemcpy(x_d, x_h, N*sizeof(int), cudaMemcpyHostToDevice);
   for (int i = 0; i < n_iter; i++) {
      cudaMemcpy(x_d, x_h, N * sizeof(int), cudaMemcpyHostToDevice);
      add_one<<<1,1024>>>(x_d, N);
      cudaMemcpy(x_h, x_d, N * sizeof(int), cudaMemcpyDeviceToHost);
      cudaDeviceSynchronize();
   }
   cudaFree(x_d);
}
```
It is compiled via `nvcc -Xcompiler -finstrument-functions test.cu -L<path-to-vftrace> -lvftrace -o test.x` and executed as `./test.x 100000`. In the resulting profile, you first notice an additional entry in the runtime summary:
```
Total CUDA time:          4.63 s
   Compute:               0.52 s
   Memcpy:                3.18 s
   Other:                 0.93 s
```
Here, you see the three components in which the GPU times are split up: Compute, Memcpy and Other. "Compute" contains the runtime spent in blocking computation kernels. "Memcpy" comprises data movements to and from the device. All other events are contained in "Other", especially wait times. In this case, the computation time of asynchronous kernels are actually included here.

Next in the profile list, there is the usual Vftrace profile:
```
Runtime profile
+--------+-----------+-----------+-----------+-----------------------------------------------------------------+-----------------------------------------------------------------+------+
| Calls  | t_excl[s] | t_excl[%] | t_incl[s] |                            Function                             |                             Caller                              | STID |
+--------+-----------+-----------+-----------+-----------------------------------------------------------------+-----------------------------------------------------------------+------+
|      1 |     3.717 |      38.5 |     9.643 |                                                            main |                                                            init |    5 |
| 200001 |     3.179 |      33.0 |     3.179 |                                                      cudaMemcpy |                                                            main |    0 |
| 100000 |     1.224 |      12.7 |     1.739 | _Z16cudaLaunchKernelIcE9cudaErrorPKT_4dim3S4_PPvmP11CUstream_st |                              _Z27__device_stub__Z7add_onePiiPii |   10 |
| 100000 |     0.904 |       9.4 |     0.904 |                                           cudaDeviceSynchronize |                                                            main |    1 |
| 100000 |     0.515 |       5.3 |     0.515 |                                                   _Z7add_onePii | _Z16cudaLaunchKernelIcE9cudaErrorPKT_4dim3S4_PPvmP11CUstream_st |    9 |
|      1 |     0.028 |       0.3 |     0.028 |                                                      cudaMalloc |                                                            main |    2 |
| 200000 |     0.028 |       0.3 |     0.028 |                                                  _ZN4dim3C1Ejjj |                                                            main |    8 |
| 100000 |     0.025 |       0.3 |     1.764 |                              _Z27__device_stub__Z7add_onePiiPii |                                                   _Z7add_onePii |    6 |
| 100000 |     0.022 |       0.2 |     1.786 |                                                   _Z7add_onePii |                                                            main |    4 |
|      1 |     0.000 |       0.0 |     0.000 |                                                        cudaFree |                                                            main |   12 |
|      1 |     0.000 |       0.0 |     0.000 |                                _ZL26__cudaUnregisterBinaryUtilv |                                                            init |    3 |
|      1 |     0.000 |       0.0 |     0.000 |                                   _ZL22____nv_dummy_param_refPv |                                _ZL26__cudaUnregisterBinaryUtilv |   11 |
|      0 |     0.000 |       0.0 |     0.000 |                                                            init |                                                            ---- |    7 |
+--------+-----------+-----------+-----------+-----------------------------------------------------------------+-----------------------------------------------------------------+------+
```
There are two things to notice. First, there exist many symbols which are not present in the source code. This is because a `.cu` file is first translated into intermediate C++ code by the CUDA compiler. It is this intermediate code which Vftrace sees, which contains these additional symbols. Second, since the intermediate code is C++, all the symbols have mangled names, even if your original code is pure C. You can use the `demangle_cpp` option to transform these symbols into better readable ones.

Finally, we give a summary of all CUDA calls encountered during the application's run, i.e. all the functions which evoked a CUpti callback:
```
--Cuda Summary--
Using 4 GPUs: NVIDIA A100-SXM4-80GB
Visible GPUs: all
+------+-----------------------+------+--------+--------------+-------------+------------+-----------------+-----------------+
| STID |       cudaName        | CBID | #Calls | t_compute[s] | t_memcpy[s] | t_other[s] | Host->Device[B] | Device->Host[B] |
+------+-----------------------+------+--------+--------------+-------------+------------+-----------------+-----------------+
|    0 |            cudaMemcpy |   31 | 200001 |        0.000 |       3.180 |      0.000 |       409604096 |       409600000 |
|    1 | cudaDeviceSynchronize |  165 | 100000 |        0.000 |       0.000 |      0.904 |               0 |               0 |
|    2 |               add_one |  211 | 100000 |        0.516 |       0.000 |      0.000 |               0 |               0 |
|    3 |            cudaMalloc |   20 |      1 |        0.000 |       0.000 |      0.028 |               0 |               0 |
|    4 |              cudaFree |   22 |      1 |        0.000 |       0.000 |      0.000 |               0 |               0 |
+------+-----------------------+------+--------+--------------+-------------+------------+-----------------+-----------------+
```
In the first column, there is the ID of the stack in which the corresponding CUDA call occurs. The runtime of the function is associated to either "Compute", "Memcpy" or "Other". For Memcpy events, the amount of data transferred is displayed, separated into data copied to and from the device.
# OpenACC
Profiling of OpenACC application based on OpenACC's internal [profiling layer](https://www.openacc.org/sites/default/files/inline-images/Specification/OpenACC.3.0.pdf) is currently in development.