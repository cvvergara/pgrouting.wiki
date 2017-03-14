# Migrating from 2.4 to 2.5

## pgr_bdAstar

**How to detect that it needs migration**

* when the output columns are (seq, id1, id2, cost)
* when your `pgr_bdAstar` ends with two boolean values
* when the inner query columns need casting

**What to do**

* Adjust the returning to the new column names (seq, path_seq, node, edge, cost, agg_cost)
* Remove the inner query casting
* Remove any contradiction
   * when the last boolean value has a value false: physically the column `reverse_cost` must **not** exist in the inner query
   * when the last boolean value has a value true: physically the column `reverse_cost` must exist in the inner query
* Remove the last boolean value


**Example**

```
SELECT seq, id1, id2, cost FROM pgr_bdAStar(
    'SELECT id::INTEGER, source::INTEGER, target::INTEGER, cost, reverse_cost, x1, y1, x2, y2
     FROM edge_table',
    4, 10, false, false);
```

migrates to

```
SELECT seq, node AS id1, edge AS id2, cost FROM pgr_bdAStar(
    'SELECT id, source, target, cost, x1, y1, x2, y2
     FROM edge_table',
    4, 10, false);
```
