# MPI-Profiling Interface

The MPI-standard defines a profiling interface intended to intercept calls to
MPI-functions and inject custom code
(see [MPI-4.0 Section 15.2](https://www.mpi-forum.org/docs/mpi-4.0/mpi40-report.pdf)).
Every MPI-function comes in two versions.
A `MPI_` prefixed version and a `PMPI_` prefixed version with identical functionality. 
```C
#include <mpi.h>
int main(int argc, char **argv) {
   MPI_Init(&argc, &argv);
   int rank;
   MPI_Comm_rank(MPI_COMM_WORLD, &rank);
   MPI_Barrier(MPI_COMM_WORLD);
   MPI_Finalize();
}
```
```C
#include <mpi.h>
int main(int argc, char **argv) {
   PMPI_Init(&argc, &argv);
   int rank;
   PMPI_Comm_rank(MPI_COMM_WORLD, &rank);
   PMPI_Barrier(MPI_COMM_WORLD);
   PMPI_Finalize();
}
```
Note that in order to compile codes with `PMPI_` symbols NEC-MPI requires the `-mpiprof` flag.
OpenMPI works without adjusting compile flags.
This redundancy of functionality allows to overwrite one of the functions without loosing the functionality.
The following example overwrites the `MPI_Barrier` function to print out information about the barrier and uses the PMPI_Barrier to retain the barrier-functionality:
```C
#include <stdio.h>
#include <mpi.h>
int MPI_Barrier(MPI_Comm comm) {
   int rank;
   PMPI_Comm_rank(comm, &rank);
   printf("Rank %d hits Barrier\n", rank);
   PMPI_Barrier(comm);
}
int main(int argc, char **argv) {
   MPI_Init(&argc, &argv);
   int rank;
   MPI_Comm_rank(MPI_COMM_WORLD, &rank);
   MPI_Barrier(MPI_COMM_WORLD);
   MPI_Finalize();
}
```
```bash
$ mpicc -o test.x test.c
$ mpirun -np 3 ./test.x
Rank 0 hits Barrier
Rank 1 hits Barrier
Rank 2 hits Barrier
```

# MPI-Profiling in Vftrace.
Vftrace overwrites every MPI-communication routine for C, Fortran, and Fortran08 (MPI-3.1) in order to collect information about send/received messages.
## MPI-Wrappers
The wrappers check if mpi-logging is active (see [[Runtime Control#Config File]]).
If it is inactive the MPI-Communication is executed utilizing the `PMPI_` functionality.
If it is active a translation routine `vftr_MPI_<function>_<language>2vftr` is called that converts the arguments.
```C
int MPI_Bcast(void *buffer, int count, MPI_Datatype datatype, int root, MPI_Comm comm) {
...
   if (vftr_no_mpi_logging()) {
      return PMPI_Bcast(buffer, count, datatype, root, comm);
   } else {
      return vftr_MPI_Bcast_c2vftr(buffer, count, datatype, root, comm);
   }
}
```
```fortran
SUBROUTINE MPI_BCAST(BUFFER, COUNT, DATATYPE, ROOT, COMM, ERROR)
...
   IF (vftr_no_mpi_logging_F()) THEN
      CALL PMPI_BCAST(BUFFER, COUNT, DATATYPE, ROOT, COMM, ERROR)
   ELSE
      CALL vftr_MPI_Bcast_f2vftr(BUFFER, COUNT, DATATYPE, ROOT, COMM, ERROR)
   END IF
END SUBROUTINE MPI_BCAST
```
```fortran
SUBROUTINE MPI_Bcast_f08(buffer, count, datatype, root, comm, error)
...
   IF (vftr_no_mpi_logging_f08()) THEN
      CALL PMPI_Bcast(buffer, count, datatype, root, comm, tmperror)
   ELSE
      CALL vftr_MPI_Bcast_f082vftr(buffer, count, datatype%MPI_VAL, root, comm%MPI_VAL, tmperror)
   END IF
   IF (PRESENT(error)) error = tmperror
END SUBROUTINE MPI_Bcast_f08
```
## Translation Layer
The translation routines (`vftr_MPI_<function>_<language>2vftr`) are called by the wrappers
in order to translate the arguments of the wrapper from C, Fortran, and Fortran08, to a common format and back.
This way the profiling logic needs to be implemented once only, resulting in less error prone code and more maintainability.
The translation layer also checks some arguments like (inter/intra-communicators, Inplace-Buffers, ...)
and calls the corresponding profiling routines, which reduces complexity of each individual profiling routine.
### C-2-vftr
For C the translation routine hands the incoming arguments over unchanged, as they are already in the correct format.
```C
int vftr_MPI_Bcast_c2vftr(void *buffer, int count, MPI_Datatype datatype, int root, MPI_Comm comm) {
   // determine if inter or intra communicator
   int isintercom;
   PMPI_Comm_test_inter(comm, &isintercom);
   if (isintercom) {
      return vftr_MPI_Bcast_intercom(buffer, count, datatype, root, comm);
   } else {
      return vftr_MPI_Bcast(buffer, count, datatype, root, comm);
   }   
}
```
### Fotran-2-vftr
The fortran wrappers need translation of the arguments to a C-like format.
On the fortran side a Fortran-C interface needs to be defined in order to implement the translation routine itself in C.
```fortran
SUBROUTINE vftr_MPI_Bcast_f2vftr(BUFFER, COUNT, F_DATATYPE, ROOT, F_COMM, F_ERROR) &
         BIND(C, name="vftr_MPI_Bcast_f2vftr")
         IMPLICIT NONE
         INTEGER BUFFER
         INTEGER COUNT
         INTEGER F_DATATYPE
         INTEGER ROOT
         INTEGER F_COMM
         INTEGER F_ERROR
      END SUBROUTINE vftr_MPI_Bcast_f2vftr
```
```C
void vftr_MPI_Bcast_f2vftr(void *buffer, MPI_Fint *count, MPI_Fint *f_datatype, MPI_Fint *root, MPI_Fint *f_comm, MPI_Fint *f_error) {
   MPI_Datatype c_datatype = PMPI_Type_f2c(*f_datatype);
   MPI_Comm c_comm = PMPI_Comm_f2c(*f_comm);
   int c_error;
   int isintercom;
   PMPI_Comm_test_inter(c_comm, &isintercom);
   if (isintercom) {
      c_error = vftr_MPI_Bcast_intercom(buffer, (int)(*count), c_datatype, (int)(*root), c_comm);
   } else {
      c_error = vftr_MPI_Bcast(buffer, (int)(*count), c_datatype, (int)(*root), c_comm);
   }   
   *f_error = (MPI_Fint) (c_error);
}
```
The translation routines and interfaces look almost identical to the ones for fortran.

## Profiling Routines
The profiling routines for blocking (e.g. bcast) and non-blocking (e.g. ibcast) are fundamentally different.

### Blocking Communication
The first action in the profiling routines is to execute the communication via the `PMPI_` functionality, while measuring the time of the communication in order to compute bandwidths.
```C
int vftr_MPI_Bcast(void *buffer, int count, MPI_Datatype datatype, int root, MPI_Comm comm) {
   long long tstart = vftr_get_runtime_nsec();
   int retVal = PMPI_Bcast(buffer, count, datatype, root, comm);
   long long tend = vftr_get_runtime_nsec();
...
```
All communications are broken up into pairwise messages in order to gather rank-to-rank information.
The precise pattern of pair messages depends on the selected communication routine.
The pairwise message information is stored in the profile and written to the vfd-files by `vftr_stroe_sync_message_info`.
```C
   if (rank == root) {
      int size;
      PMPI_Comm_size(comm, &size);
      for (int i=0; i<size; i++) {
         vftr_store_sync_message_info(send, count, datatype, i, -1, 
                                      comm, tstart, tend);
      }   
   } else {
      vftr_store_sync_message_info(recv, count, datatype, root, -1, 
                                   comm, tstart, tend);
   }
```
Last the overhead of the profiling is added to the profiling information.
The overhead of the wrappers and translation layers is ignored.
Measuring and storing it would introduce a comparatively large overhead.
```C
   
   long long t2end = vftr_get_runtime_nsec();
   vftr_accumulate_mpiprofiling_overhead(&(my_profile->mpiprof), t2end-t2start);
```
