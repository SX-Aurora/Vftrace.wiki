Vftrace groups profiled function not by name, but by the context in which they were called.
```C
int foo() {return 1;} 
int bar() {return foo();} 
int main(int argc, char** argv) {
   foo();
   bar();
   return 0;
}
```
The function `foo` is called in two different contexts:
Once in `main`, and once again in `bar`, which in turn was called by main.
This is reflected in the resulting profile, where the `foo` function appears twice.
```
Runtime profile
+-------+-----------+-----------+-----------+----------+--------+------+
| Calls | t_excl[s] | t_excl[%] | t_incl[s] | Function | Caller | STID |
+-------+-----------+-----------+-----------+----------+--------+------+
|     1 |     0.000 |      48.5 |     0.000 |     main |   init |    0 | 
|     1 |     0.000 |      22.6 |     0.000 |      foo |   main |    2 | 
|     1 |     0.000 |      14.8 |     0.000 |      bar |   main |    4 | 
|     1 |     0.000 |      14.0 |     0.000 |      foo |    bar |    3 | 
|     0 |     0.000 |       0.0 |     0.000 |     init |   ---- |    1 | 
+-------+-----------+-----------+-----------+----------+--------+------+
```
For each function call the entire callstack is known to vftrace as can be seen by the stack list in the logfile:
```
Global call stacks:
-----------------------------
   STID   Call stack    
-----------------------------
  STID0   main<init    
  STID1   init    
  STID2   foo<main<init    
  STID3   foo<bar<main<init  
  STID4   bar<main<init    
-----------------------------
```

Each function and its context is represented by a struct.
Information not related to the stack-structure is omitted.
```C
typedef struct {
   int caller;
   int maxcallees;
   int ncallees;
   int *callees;
} stack_t;
```
The stacks are arranged in a stacktree:
```C
typedef struct {
   int nstacks;
   int maxstacks;
   stack_t *stacks;
} stacktree_t;
```
The nstacks/maxstacks help to find a balance between array size and frequent reallocation of the array.
The array `stacks` in the stacktree is allocated to `maxstacks`, while `nstacks` is the number of actual stacks stored in the array.
If enough stacks are stored in the array (`nstacks == maxstacks`) `maxstacks` is increased and the `stacks` reallocated.
This system of growing an array is also used in the `callees` array in the `stack_t` struct.

A stack has information about its `caller`, which is stored as the array index in the `stacks` array.
The information is not stored as reference/pointer to the corresponding stack,
because reallocating the stacks array would render any pointer invalid.
This array index is also called the "localID".
The other information a stack holds is about the callees, the functions which are called by this stack.
Because the amount of callees is not known and can increase during execution of the application, the reallocation scheme is employed here, also.
The `callees` list contains the array indices of the called stacks in the stacks array of the stacktree.

Upon [[Initialization]] of Vftrace the first stack (`init`) is put into the stack tree.
If function entry hook ([[Function Hooks]]) is called, or a region is started ([[User Functions#User Regions]]) it is first checked, if it is already in the list of callees of the current stack.
(see [[Threadsafe Stack Tracking]] for more information on "current stack").
If it is a new callee it is appended to the `stacks` list and inserted into the `callees` list of the caller.
By keeping track of the "current" stack the complete call structure of the application is represented in the vftrace-stacktree, making it possible to make context distinguishing profiles.

With the code given above the process of constructing the stack tree will approximately go like this:
1. Init Vftrace:
```
Current Stack ID: 0
        +--------+
LocalID | 0      |
Name    | "init" |
Caller  | -1     |
Callees |        |
        +--------+
```
2. Enter `main`
```
Current Stack ID: 1
        +--------+--------+
LocalID | 0      | 1      |
Name    | "init" | "main" |
Caller  | -1     | 0      |
Callees | 0      |        |
        +--------+--------+
```
3. Enter `foo`
```
Current Stack ID: 2
        +--------+--------+--------+
LocalID | 0      | 1      | 2      |
Name    | "init" | "main" | "foo"  |
Caller  | -1     | 0      | 1      |
Callees | 0      | 2      |        |
        +--------+--------+--------+
```
4. Exit `foo`
```
Current Stack ID: 1
        +--------+--------+--------+
LocalID | 0      | 1      | 2      |
Name    | "init" | "main" | "foo"  |
Caller  | -1     | 0      | 1      |
Callees | 0      | 2      |        |
        +--------+--------+--------+
```
5. Enter `bar`
```
Current Stack ID: 3
        +--------+--------+--------+--------+
LocalID | 0      | 1      | 2      | 3      |
Name    | "init" | "main" | "foo"  | "bar"  |
Caller  | -1     | 0      | 1      | 1      |
Callees | 0      | 2,3    |        |        |
        +--------+--------+--------+--------+
```
6. Enter `foo`
```
Current Stack ID: 4
        +--------+--------+--------+--------+--------+
LocalID | 0      | 1      | 2      | 3      | 4      |
Name    | "init" | "main" | "foo"  | "bar"  | "foo"  |
Caller  | -1     | 0      | 1      | 1      | 3      |
Callees | 0      | 2,3    |        | 4      |        |
        +--------+--------+--------+--------+--------+
```
7. Exit `foo`
```
Current Stack ID: 3
        +--------+--------+--------+--------+--------+
LocalID | 0      | 1      | 2      | 3      | 4      |
Name    | "init" | "main" | "foo"  | "bar"  | "foo"  |
Caller  | -1     | 0      | 1      | 1      | 3      |
Callees | 0      | 2,3    |        | 4      |        |
        +--------+--------+--------+--------+--------+
```
8. Exit `bar`
```
Current Stack ID: 1
        +--------+--------+--------+--------+--------+
LocalID | 0      | 1      | 2      | 3      | 4      |
Name    | "init" | "main" | "foo"  | "bar"  | "foo"  |
Caller  | -1     | 0      | 1      | 1      | 3      |
Callees | 0      | 2,3    |        | 4      |        |
        +--------+--------+--------+--------+--------+
```
9. Exit `main`
```
Current Stack ID: 0
        +--------+--------+--------+--------+--------+
LocalID | 0      | 1      | 2      | 3      | 4      |
Name    | "init" | "main" | "foo"  | "bar"  | "foo"  |
Caller  | -1     | 0      | 1      | 1      | 3      |
Callees | 0      | 2,3    |        | 4      |        |
        +--------+--------+--------+--------+--------+
```

This linear representation corresponds to the layout in memory.
The treelike nature of the calltree looks like this:
```
"init"
  |
  +--"main"
       |
       +--"foo"
       |
       +--"bar"
            |
            +--"foo"
```