Vftrace provides a few functions to aid users in producing more useful profiles.
In order to use these functions users need to include the vftrace header in C/C++ or use the vftrace module in Fortran and add the vftrace include path to the compilation:
```C
#include <vftrace.h>
```
```Fortran90
USE vftrace
```
# User Regions
User regions enable users to separate code snippets in their code as if they were in their own callstack,
thus appearing separated in the profile tables.
A region is started with `vftrace_region_begin(<string>)` and ended with `vftrace_regin_end(<string>)` where `<string>` is the name that appears in the profile.
## Example
Here is a code example (First in C then in Fortran) with two sections: Init, and MatMul:
```C
#include <stdlib.h>
#include <vftrace.h>
int main() {
   int n = 2048;
   double *a=(double*)malloc(n*n*sizeof(double));
   double *b=(double*)malloc(n*n*sizeof(double));
   double *c=(double*)malloc(n*n*sizeof(double));
   // Init
   vftrace_region_begin("init_mat");
   for (int i=0; i<n; i++) {
      for (int j=0; j<n; j++) {
         a[i*n+j] = i-j;
         b[i*n+j] = i+j;
         c[i*n+j] = 0.0;
      }
   }
   vftrace_region_end("init_mat");
   // MatMul
   vftrace_region_begin(“mat_op");
   for (int i=0; i<n; i++) {
      for (int k=0; k<n; k++) {
         for (int j=0; j<n; j++) {
            c[i*n+j] += a[i*n+k]*b[k*n+j];
         }
      }   
   }
   vftrace_region_end(“mat_op");
   free(a); free(b); free(c);
}
```
```Fortran
PROGRAM mat 
   USE vftrace
   IMPLICIT NONE
   INTEGER, PARAMETER :: n = 2048
   REAL(8), DIMENSION(n,n) :: a,b,c
   INTEGER :: i, j, k
   ! Init
   CALL vftrace_region_begin("init_mat");
   DO i = 1, n
      DO j = 1, n
         a(i,j) = (i-1)-(j-1)
         b(i,j) = (i-1)+(j-1)
         c(i,j) = 0.0 
      END DO
   END DO
   CALL vftrace_region_end("init_mat");
   ! MatMul
   CALL vftrace_region_begin(“mat_op");
   DO j = 1, n
      DO k = 1, n
         DO i = 1, n
            c(i,j) = c(i,j) + a(i,k)*b(k,j)
         END DO
      END DO
   END DO
   CALL vftrace_region_end(“mat_op");
END PROGRAM mat
```
If it weren't obvious which section would be more time consuming it would be desirable to time them independently from each other without seperating each section into its own function/subroutine. Vftrace user regions allow to simply seperate them with two additional lines of code from the rest of the routine.
The example codes given above will result in the following profiles (First C then Fortran):
```bash
$ gcc -O3 -g -finstrument-functions -I{vftr_path}/include/ \
   -o cregions.x cregions.c –L{vftr_path}/lib/ -lvftrace
$ ./cregions.x
$ cat cregions.x_all.log
...
Runtime profile
+-------+-----------+-----------+-----------+----------+--------+------+
| Calls | t_excl[s] | t_excl[%] | t_incl[s] | Function | Caller | STID |
+-------+-----------+-----------+-----------+----------+--------+------+
|     1 |     7.901 |      99.3 |     7.901 |   mat_op |   main |    0 | 
|     1 |     0.051 |       0.6 |     0.051 | init_mat |   main |    3 | 
|     1 |     0.005 |       0.1 |     7.958 |     main |   init |    1 | 
|     0 |     0.000 |       0.0 |     0.000 |     init |   ---- |    2 | 
+-------+-----------+-----------+-----------+----------+--------+------+
...
```
```bash
$ gfortran -O3 -g -finstrument-functions -I{vftr_path}/include/ \
   -o fregions.x fregions.F90 –L${vftr_path}/lib/ -lvftrace
$ ./fregions.x
$ cat fregions.x_all.log
...
Runtime profile
+-------+-----------+-----------+-----------+----------+--------+------+
| Calls | t_excl[s] | t_excl[%] | t_incl[s] | Function | Caller | STID |
+-------+-----------+-----------+-----------+----------+--------+------+
|     1 |     7.898 |      99.3 |     7.898 |   mat_op |   MAIN |    2 |
|     1 |     0.053 |       0.7 |     0.053 | init_mat |   MAIN |    0 | 
|     1 |     0.000 |       0.0 |     7.951 |     MAIN |   main |    3 | 
|     1 |     0.000 |       0.0 |     7.951 |     main |   init |    1 | 
|     0 |     0.000 |       0.0 |     0.000 |     init |   ---- |    4 | 
+-------+-----------+-----------+-----------+----------+--------+------+
...
```