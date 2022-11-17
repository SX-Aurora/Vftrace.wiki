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
# Pause / Resume
The pause and resume functionality of vftrace allows to skip profiling certain parts of the code.
This is desirable for several reasons. First if these parts are of no interest, thus would clutter the profiles making it less clear.
Second if the instrumentation and thus profiling of them would introduce a massive overhead. Paused section bear almost no instrumentation overhead, in contrast to Vftrace, where every function entry/exit comes with a certain amount of overhead.
A third reason to pause profiling for certain sections is file size.
The logfile and especially vfd-files can be considerably smaller if profiling is concentrated on a few regions of interest.
Profiling can be paused by calling `vftrace_pause()` and resumed by calling `vftrace_resume()`.
The paused section is included as its own entry in the profile table with the name `vftrace_pause`.
It is important that `vftrace_pause()` and `vftrace_resume()` are called from within the same function.
Otherwise it could break stacktree creation thus leading to useless profiles.
## Example
Here is a code example where the profile is cluttered by a bunch of initialization functions, making it harder to find the profiled function.
```C
#include <stdlib.h>
#include <vftrace.h>
double set1(int i, int v) {i*v/1.3;}
void setall(int n, int v, double *a) {
   for (int i=0; i<n; i++) {a[i] = set1(i,v);}
}
void init_a(int n, double *a){setall(n,1.0,a);}
void init_b(int n, double *b){setall(n,2.0,b);}
void init_c(int n, double *c){setall(n,0.0,c);}
void triad(int n, double *a, 
           double *b, double *c) {
   for (int i=0; i<n; i++) {
      c[i] = 0.1*c[i] + a[i]*b[i];
   }   
}
int main() {
   int n = 1024*1024*8;
   double *a=(double*)malloc(n*sizeof(double));
   double *b=(double*)malloc(n*sizeof(double));
   double *c=(double*)malloc(n*sizeof(double));
   vftrace_pause();
   init_a(n, a); 
   init_b(n, b); 
   init_c(n, c); 
   vftrace_resume();
   triad(n,a,b,c);
   free(a); free(b); free(c);
}
```
The resulting profile without the pause and resume functionality is:
```
Runtime profile
+---------+-----------+-----------+-----------+----------+--------+------+
|  Calls  | t_excl[s] | t_excl[%] | t_incl[s] | Function | Caller | STID |
+---------+-----------+-----------+-----------+----------+--------+------+
| 8388608 |     1.661 |      18.2 |     1.661 |     set1 | setall |   10 |
| 8388608 |     1.625 |      17.8 |     1.625 |     set1 | setall |    9 |
|       1 |     1.580 |      17.3 |     3.241 |   setall | init_b |    7 | 
|       1 |     1.539 |      16.9 |     3.163 |   setall | init_a |    3 | 
| 8388608 |     1.370 |      15.0 |     1.370 |     set1 | setall |   11 |
|       1 |     1.307 |      14.3 |     2.677 |   setall | init_c |    5 | 
|       1 |     0.021 |       0.2 |     0.021 |    triad |   main |    0 | 
|       1 |     0.011 |       0.1 |     9.113 |     main |   init |    4 | 
|       1 |     0.000 |       0.0 |     3.241 |   init_b |   main |    1 | 
|       1 |     0.000 |       0.0 |     2.677 |   init_c |   main |    6 | 
|       1 |     0.000 |       0.0 |     3.163 |   init_a |   main |    2 | 
|       0 |     0.000 |       0.0 |     0.000 |     init |   ---- |    8 | 
+---------+-----------+-----------+-----------+----------+--------+------+
```
Whereas the profile with pause/resume does not only show a faster overall execution time, but is also less cluttered:
```
Runtime profile
+-------+-----------+-----------+-----------+---------------+--------+------+
| Calls | t_excl[s] | t_excl[%] | t_incl[s] |   Function    | Caller | STID |
+-------+-----------+-----------+-----------+---------------+--------+------+
|     1 |     0.972 |      96.6 |     0.972 | vftrace_pause |   main |    3 | 
|     1 |     0.021 |       2.0 |     0.021 |         triad |   main |    0 | 
|     1 |     0.014 |       1.4 |     1.006 |          main |   init |    1 | 
|     0 |     0.000 |       0.0 |     0.000 |          init |   ---- |    2 | 
+-------+-----------+-----------+-----------+---------------+--------+------+
```