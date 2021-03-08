Vftrace can create MPI load balance overviews. There are two ways to do so:

# Loadinfo for the entire profile

By setting the environment variable `VFTR_COMPLETE_MPI_SUMMARY`, a table containing all function stacks (the same as in the profile table) is printed. It has the following form:

```
Imbalance computed as: max (T - T_avg)
----------------------------------------------------------------------------------------------------------------------------------------------------------------------
|                                                     Function | Stack ID |  Calls | Avg. time [s] |   Min. time [s] | Max. time [s] | Imbalance [%] | This rank [s] |
----------------------------------------------------------------------------------------------------------------------------------------------------------------------
|                                                func_1 |      785 |     22 |         14.51 |       0.54(63) |    14.86( 0) |         96.25 |         14.86 |
|                                               func_2 |      367 |      3 |          8.17 |       8.13(11) |     8.17( 0) |          0.39 |          8.17 |
|                                                 func_3 |      220 |     19 |          5.29 |       5.26(62) |     5.32( 3) |          0.59 |          5.32 |
|                                        func_4 |      460 |     61 |          5.28 |       0.07(63) |     5.40( 3) |         98.73 |          5.40 |
```
# Loadinfo for selected stacks