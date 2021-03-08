Vftrace can create MPI load balance overviews. There are two ways to do so:

# Loadinfo for the entire profile

By setting the environment variable `VFTR_COMPLETE_MPI_SUMMARY`, a table containing all function stacks (the same as in the profile table) is printed. It has the following form:

```
Imbalance computed as: max (T - T_avg)
------------------------------------------------------------------------------------------------------------------
| Function | Stack ID |  Calls | Avg. time [s] |   Min. time [s] | Max. time [s] | Imbalance [%] | This rank [s] |
------------------------------------------------------------------------------------------------------------------
|   func_1 |      785 |     22 |         14.51 |        0.54(63) |     14.86( 0) |         96.25 |         14.86 |
|   func_2 |      367 |      3 |          8.17 |        8.13(11) |      8.17( 0) |          0.39 |          8.17 |
|   func_3 |      220 |     19 |          5.29 |        5.26(62) |      5.32( 3) |          0.59 |          5.32 |
|   func_4 |      460 |     61 |          5.28 |        0.07(63) |      5.40( 3) |         98.73 |          5.40 |
```
The loadbalance table is located behind the profile table. 
Note that global stack IDs which are not present on the given rank are not included in this table. Also, the average, minimum and maximum are only evaluated on the ranks which contain that stack ID.
# Loadinfo for selected stacks
The environment variable `VFTR_PRINT_STACK_PROFILE` accepts a regular expression to select function names for which MPI load infos should be printed. Especially, this allows to trace all MPI functions by specifying `VFTR_PRINT_STACK_PROFILE="MPI\_*|mpi\_*"`. This creates a load info table like e.g.

```Total time spent in MPI for rank 0: 11.211846 s
Imbalance computed as: max (T - T_avg)
--------------------------------------------------------------------------------------------------------------------------------------------------------
|    Function |  %MPI | Calls | Total send  | Total recv. | Avg. time [s] |   Min. time [s] | Max. time [s] | Imbalance [%] | This rank [s] |
--------------------------------------------------------------------------------------------------------------------------------------------------------
|   mpi_bcast |  7.85 |  7200 |     128 MiB |      68 KiB |          7.62 |        0.55(63) |      8.13(39) |         92.80 |          0.88 |
| mpi_barrier | 19.75 |  2395 |       0   B |       0   B |          3.01 |        0.00(63) |      3.69(10) |        100.00 |          2.21 |
|    mpi_init | 25.45 |     1 |       0   B |       0   B |          2.86 |        2.82(48) |      2.93( 8) |          2.23 |          2.85 |
| mpi_scatter | 17.44 |  2149 |       1 GiB |     105 MiB |          1.63 |        1.47(47) |      1.96( 0) |         19.80 |          1.96 | 
```
Vftrace automatically detects when among the selected functions, there are MPI functions. In this case, it displays more information specifically for MPI. Such as, in the first line, of the load information section, the total time spent in MPI for the given rank is printed. Moreover, two additional lines display the data size send and received in total by MPI on this rank.