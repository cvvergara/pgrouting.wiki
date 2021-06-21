# Making compilation faster

The compilation is slowed down when having an `#include "file.h"` directive on an ".h" or ".hpp" when the `file.h` defines a class or structure, if there is no data created with the class or structure defined in "file.h"

In pgRouting C & C++ code use C structures in order to compile due to PostgreSQL been linked with pgRouting's code.

Basically the changes that need to be done are:
On a header file (.h/.hpp):
Change
```
#include "c_types/matrix_cell_t.h"
```
to:
```
typedef struct Matrix_cell_t Matrix_cell_t;
```
On a code file (.c/.cpp) where needed
Add the line:
```
#include "c_types/matrix_cell_t.h"
```

List of related files/issues:

| file | issue |
|----|---|
include/c_types/column_info_t.h
include/c_types/contracted_rt.h
include/c_types/coordinate_t.h
include/c_types/delauny_t.h
include/c_types/general_path_element_t.h
include/c_types/geom_text_rt.h
include/c_types/graph_enum.h
include/c_types/line_graph_full_rt.h
include/c_types/line_graph_rt.h
include/c_types/matrix_cell_t.h
include/c_types/pgr_basic_edge_t.h
include/c_types/pgr_bipartite_rt.h
include/c_types/pgr_boyer_t.h
include/c_types/pgr_combination_t.h
include/c_types/pgr_components_rt.h
include/c_types/pgr_costFlow_t.h
include/c_types/pgr_edge_t.h
include/c_types/pgr_edge_xy_t.h
include/c_types/pgr_flow_t.h
include/c_types/pgr_ltdtree_rt.h
include/c_types/pgr_makeConnected_t.h
include/c_types/pgr_mst_rt.h
include/c_types/pgr_point_t.h
include/c_types/pgr_prim_rt.h
include/c_types/pgr_randomSpanningTree_t.h
include/c_types/pgr_stoerWagner_t.h
include/c_types/pgr_topologicalSort_t.h
include/c_types/pgr_vertex_color_rt.h
include/c_types/pickDeliver/general_vehicle_orders_t.h
include/c_types/pickDeliver/pickDeliveryOrders_t.h
include/c_types/pickDeliver/vehicle_t.h
include/c_types/point_on_edge_t.h
include/c_types/restriction_t.h
include/c_types/routes_t.h
include/c_types/transitiveClosure_rt.h
include/c_types/trsp/trsp.h
include/c_types/trsp_types.h

# General working steps:

- Choose the issue that you are planning to solve
- State in the issue that is your plan to solve the issue
- Work on the issue
- After the first commit where you change the file that has the struct
  - make a pull request to `develop` branch as a `Draft`
  - mentioning the issue you are going to solve
- After making all adjustments to the code
  - commit them and push 
  - verify the actions work
  - Remove the `Draft` state


# Detailed process

This guideline is written using Unix commands.

## Create a fork
To develop is better to do it in your own fork, so first you need to
Create a fork of the repository:
https://github.com/pgRouting/pgrouting/tree/develop/
We call **fork** to the "copy" of the repository
For example this is Vicky's fork: 
https://github.com/cvvergara/pgrouting

## Create a clone of your fork
A Clone resides on your computer
```
git clone https://github.com/cvvergara/pgrouting
```
The command will create a directory named pgrouting
Go to the root of the repository:
```
cd pgrouting
```

## Make sure the work is done on the current contents
First add as a remote the main repository
```
git remote add upstream https://github.com/pgRouting/pgrouting
git fetch upstream
```

## choose the issue you 
Branch out from `develop` and name the working branch with the issue you are fixing
```
git checkout upstream/develop
git status
```
the last message will have the:
```
You are in 'detached HEAD' state ....
```
## The issues are related to the files in this directory

https://github.com/pgRouting/pgrouting/blob/develop/include/c_types/

From the file:
https://github.com/pgRouting/pgrouting/blob/master/include/c_types/pgr_edge_t.h#L43
`pgr_edge_t` is the one to fix, lets see how much work it implies:

```
git grep --name-only pgr_edge_t | wc -l
144
```
which means that that fix will need to affect 144 files (that is why its **not** a *good first issue*)

https://github.com/pgRouting/pgrouting/blob/master/include/c_types/matrix_cell_t.h#L41
```
git grep --name-only Matrix_cell_t | wc -l
18
```

This is the one that its going to be used as for the guid which is issue #1234

## Create the working branch
Create the working branch, and push. making sure that the actions are executed:
```
git switch -c issue1234
```
Go to your fork and click the "Actions" button

## edit the file
Using the editor of your preference, edit the file:
`include/c_types/matrix_cell_t.h`

Change from:
```
typedef struct matrix_cell {
    int64_t from_vid;
    int64_t to_vid;
    double cost;
} Matrix_cell_t;
```
- remove `typedef`
- the name on the last line is used on after the `struct` word
the final result:
```
struct Matrix_cell_t {
    int64_t from_vid;
    int64_t to_vid;
    double cost;
};
```


In some cases originally the code looks like this:
```
typedef struct {
    int64_t from_vid;
    int64_t to_vid;
    double cost;
} Matrix_cell_t;
```
The final result is the same as above

Add the change and commit
```
git add include/c_types/matrix_cell_t.h
git commit -m '[c_gypes] fixing matrix_cell_t.h'
```
you can optionally push, but the actions will fail at this point 

## The compiler is your best friend

prepare for compilation as follows:
```
mkdir build
cd build
cmake ..
```
Now, let the compiler tell you the file that needs change:
```
make
```
From the compilation:
```
[  4%] Building C object src/common/CMakeFiles/common.dir/matrixRows_input.c.o
In file included from /home/vicky/pgrouting/pgrouting/cvvergara/src/common/matrixRows_input.c:25:
/home/vicky/pgrouting/pgrouting/cvvergara/include/c_common/matrixRows_input.h:40:9: error: expected declaration specifiers or ‘...’ before ‘Matrix_cell_t’
         Matrix_cell_t **distaces,
         ^~~~~~~~~~~~~
/home/vicky/pgrouting/pgrouting/cvvergara/src/common/matrixRows_input.c:45:9: error: expected declaration specifiers or ‘...’ before ‘Matrix_cell_t’
         Matrix_cell_t *distance) {
         ^~~~~~~~~~~~~
/home/vicky/pgrouting/pgrouting/cvvergara/src/common/matrixRows_input.c:58:9: error: expected declaration specifiers or ‘...’ before ‘Matrix_cell_t’
         Matrix_cell_t **rows,
```
there are 2 files that need adjustment:
- `include/c_common/matrixRows_input.h`
- `src/common/matrixRows_input.c`

### fixing a header
Always start with the header file in this case `include/c_common/matrixRows_input.h`

This needs to be modified, basically instead of the `include` directive have a `typedef`
https://github.com/pgRouting/pgrouting/blob/develop/include/c_common/matrixRows_input.h#L31
change:
```
#include "c_types/matrix_cell_t.h"
```
to:
```
typedef struct Matrix_cell_t Matrix_cell_t;
```
### fixing the code

In the C/C++ file is where the `#include "c_types/matrix_cell_t.h"` line should go
https://github.com/pgRouting/pgrouting/blob/develop/src/common/matrixRows_input.c#L33
preferably before `common` includes
For example after adding to the file `src/common/matrixRows_input.c` the line:
```
...
#include "c_types/column_info_t.h"
#include "c_types/matrix_cell_t.h"
...
```

## compile again
```
make
```
Some times there is a lot of things going on:
```
[ 17%] Building C object src/allpairs/CMakeFiles/allpairs.dir/floydWarshall.c.o
In file included from /home/vicky/pgrouting/pgrouting/cvvergara/src/allpairs/floydWarshall.c:40:
/home/vicky/pgrouting/pgrouting/cvvergara/include/drivers/allpairs/floydWarshall_driver.h:55:5: error: unknown type name ‘Matrix_cell_t’
     Matrix_cell_t **ret_matrix,
     ^~~~~~~~~~~~~
/home/vicky/pgrouting/pgrouting/cvvergara/src/allpairs/floydWarshall.c:50:9: error: unknown type name ‘Matrix_cell_t’
         Matrix_cell_t **result_tuples,
         ^~~~~~~~~~~~~
/home/vicky/pgrouting/pgrouting/cvvergara/src/allpairs/floydWarshall.c: In function ‘_pgr_floydwarshall’:
/home/vicky/pgrouting/pgrouting/cvvergara/src/allpairs/floydWarshall.c:108:5: error: unknown type name ‘Matrix_cell_t’; use ‘struct’ keyword to refer to the type
     Matrix_cell_t  *result_tuples = NULL;
     ^~~~~~~~~~~~~
     struct 
/home/vicky/pgrouting/pgrouting/cvvergara/src/allpairs/floydWarshall.c:132:9: warning: implicit declaration of function ‘process’ [-Wimplicit-function-declaration]
         process(
         ^~~~~~~
/home/vicky/pgrouting/pgrouting/cvvergara/src/allpairs/floydWarshall.c:160:22: error: ‘Matrix_cell_t’ undeclared (first use in this function)
     result_tuples = (Matrix_cell_t*) funcctx->user_fctx;
                      ^~~~~~~~~~~~~
/home/vicky/pgrouting/pgrouting/cvvergara/src/allpairs/floydWarshall.c:160:22: note: each undeclared identifier is reported only once for each function it appears in
/home/vicky/pgrouting/pgrouting/cvvergara/src/allpairs/floydWarshall.c:160:36: error: expected expression before ‘)’ token
     result_tuples = (Matrix_cell_t*) funcctx->user_fctx;
                                    ^
In file included from /home/vicky/pgrouting/pgrouting/cvvergara/include/c_common/postgres_connection.h:29,
                 from /home/vicky/pgrouting/pgrouting/cvvergara/src/allpairs/floydWarshall.c:32:
/home/vicky/pgrouting/pgrouting/cvvergara/src/allpairs/floydWarshall.c:173:68: error: request for member ‘from_vid’ in something not a structure or union
         values[0] = Int64GetDatum(result_tuples[funcctx->call_cntr].from_vid);
                                                                    ^
/home/vicky/pgrouting/pgrouting/cvvergara/src/allpairs/floydWarshall.c:175:68: error: request for member ‘to_vid’ in something not a structure or union
         values[1] = Int64GetDatum(result_tuples[funcctx->call_cntr].to_vid);
                                                                    ^
/home/vicky/pgrouting/pgrouting/cvvergara/src/allpairs/floydWarshall.c:177:69: error: request for member ‘cost’ in something not a structure or union
         values[2] = Float8GetDatum(result_tuples[funcctx->call_cntr].cost);

```
But again lets detect the files that need to be modified:

- `include/drivers/allpairs/floydWarshall_driver.h`
  - header file
  - change `#include "c_types/matrix_cell_t.h"` to `typedef struct Matrix_cell_t Matrix_cell_t;`
- src/allpairs/floydWarshall.c
  - code file
  - add line `#include "c_types/matrix_cell_t.h"`
    - if there is a: `#include "c_common/postgres_connection.h"` line put the new line after it

**compile again**
```
make
```
the first lines of the error is:
```
In file included from /home/vicky/pgrouting/pgrouting/cvvergara/src/allpairs/floydWarshall_driver.cpp:36:
/home/vicky/pgrouting/pgrouting/cvvergara/include/allpairs/pgr_allpairs.hpp: In member function ‘void Pgr_allpairs<G>::make_result(const G&, const std::vector<std::vector<double> >&, size_t&, Matrix_cell_t**) const’:
/home/vicky/pgrouting/pgrouting/cvvergara/include/allpairs/pgr_allpairs.hpp:207:43: warning: invalid use of incomplete type ‘Matrix_cell_t’ {aka ‘struct Matrix_cell_t’}
                      (*postgres_rows)[seq].from_vid = graph[v_i].id;
```
and now detecting `include/allpairs/pgr_allpairs.hpp` as the next file to edit, which is a header

**and compile again**
- `include/drivers/allpairs/johnson_driver.h`
  - header file
  - change `#include "c_types/matrix_cell_t.h"` to `typedef struct Matrix_cell_t Matrix_cell_t;`
- `src/allpairs/johnson.c`
  - code file
  - add line `#include "c_types/matrix_cell_t.h"`
    - if there is a: `#include "c_common/postgres_connection.h"` line put the new line after it

### Huston we have a problem:
From the next compilation:
```
[ 28%] Building CXX object src/tsp/CMakeFiles/tsp.dir/TSP_driver.cpp.o
In file included from /home/vicky/pgrouting/pgrouting/cvvergara/src/tsp/TSP_driver.cpp:38:
/home/vicky/pgrouting/pgrouting/cvvergara/include/cpp_common/Dmatrix.h:123:36: error: ‘matrix_cell’ was not declared in this scope
     void set_ids(const std::vector<matrix_cell> &data_costs);
                                    ^~~~~~~~~~~
/home/vicky/pgrouting/pgrouting/cvvergara/include/cpp_common/Dmatrix.h:123:36: note: suggested alternative: ‘Matrix_cell_t’
     void set_ids(const std::vector<matrix_cell> &data_costs);
                                    ^~~~~~~~~~~
                                    Matrix_cell_t
/home/vicky/pgrouting/pgrouting/cvvergara/include/cpp_common/Dmatrix.h:123:47: error: template argument 1 is invalid
     void set_ids(const std::vector<matrix_cell> &data_costs);
```
- include/cpp_common/Dmatrix.h
  - change `#include "c_types/matrix_cell_t.h"` to `typedef struct Matrix_cell_t Matrix_cell_t;`
But also change the `matrix_cell` to `Matrix_cell_t` to be consistent

## its time for a break or it compiles completluy:
commit and push
```
# to verify that no other file was modified accidentally
git status  
git commit -a -m '[C/C++] some adjustments because of change on matrix_cell_t.h'
git push
```





