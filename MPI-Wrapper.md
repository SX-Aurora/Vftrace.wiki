Vftrace has wrappers to MPI function calls. These wrappers are instrumented and call a `vftr_MPI` version of the function. The wrappers for C and Fortran both call the same `vftr_MPI` routine to reduce code duplication and enable easier maintenance.
```C
int MPI_Send(const void *buf, int count, MPI_Datatype datatype,
             int dest, int tag, MPI_Comm comm) {
   return vftr_MPI_Send(buf, count, datatype, dest, tag, comm);
}
```
In these `vftr_MPI`-functions the communication is executed by calling the corresponding PMPI function:

```C
int vftr_MPI_Send(const void *buf, int count, MPI_Datatype datatype,
                  int dest, int tag, MPI_Comm comm) {

   // disable profiling based on the Pcontrol level
   if (vftrace_Pcontrol_level == 0) {
      return PMPI_Send(buf, count, datatype, dest, tag, comm);
   } else {
      long long tstart = vftr_get_runtime_usec();
      int retVal = PMPI_Send(buf, count, datatype, dest, tag, comm);
      long long tend = vftr_get_runtime_usec();

      vftr_store_sync_message_info(send, count, datatype, dest, tag, comm, tstart, tend);

      return retVal;
   }
}
```
The `PMPI_` symbols do the same as their `MPI_` counterpart. This way, the MPI functions as used by the application are instrumented. The functionality inside the wrapper enables in-depth MPI sampling. The vftrace MPI-wrapper record which ranks are communicating (who sends, who receives), the message size, message type, and communication time. Non blocking communication is sampled by registering the non blocking call's request and checking for completion from time to time in the background. Persistent requests are registered and handled like normal non blocking calls upon calling `MPI_Start` or `MPI_Startall`. For collective communications inter- and intra-communicators are distinguished and handled to reflect their unique communication patterns. Special buffers like `MPI_IN_PLACE` are taken care of and handled accordingly.

