Vftrace allows for profiling of GPU-accelerated programs using the CUDA or OpenACC.
# CUDA
CUDA calls can be traced using the [CUpti](https://docs.nvidia.com/cuda/cupti/index.html) interface. Within CUpti, callbacks can be registered for various kinds of CUDA API events (cudaMalloc, cudaMemcpy, ...) and CUDA internal events (e.g. kernel launches). When CUDA support is enabled, Vftrace registers callback functions which are identical to the usual function hooks. This way, CUDA functions appear in the function stack together with regular functions. On top of that, a dedicated overview table is appended to the profile table which lists all CUDA functions with their profile values.
## Compiling Vftrace
Add the `--with-cupti` argument to your configure call. The argument is the CUDA installation directory, e.g. `/usr/local/cuda-11.7`. The configure script checks if libcupti is present there and if that library contains the `cuptiSubscribe` symbol. 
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
# OpenACC
[OpenACC](https://www.openacc.org/sites/default/files/inline-images/Specification/OpenACC.3.0.pdf)