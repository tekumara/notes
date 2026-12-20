# Smallpond

[Smallpond](https://github.com/deepseek-ai/smallpond) uses explicitly partitioned dataflow with a storage-backed shuffle.

In plain English:

> Ray coordinates many independent DuckDB jobs, while Parquet files on shared storage carry the data between processing stages.

## Architecture

The architecture separates 4 responsibilities:

- control plane — Ray Core schedules tasks and passes dataset and file references
- compute engine — each task runs DuckDB against its assigned partition
- data plane — shared storage holds input, intermediate and output Parquet files
- physical planning — the programmer chooses partition counts and keys, rather than a distributed SQL optimiser doing it automatically

## Processing pattern

For a key-based operation, the pattern is:

```text
Input files
    → parallel readers and hash partitioners
    → bucketed Parquet files on shared storage
    → partition-local DuckDB queries
```

This is MapReduce-style execution. DuckDB replaces much of the handwritten map and reduce logic. Shared Parquet files provide the shuffle, or exchange, layer.

## Benefits and trade-offs

The attraction is simplicity: compose powerful single-machine SQL engines into a distributed pipeline without keeping bulk intermediate data in Ray’s object store.

The trade-offs are:

- intermediate file reads and writes add work
- performance depends heavily on shared-storage throughput
- the programmer must partition data correctly

## Short description

> A shared-storage, stage-based processing architecture combining explicit hash partitioning, partition-local SQL execution, and file-materialised exchanges.

## Operations

Smallpond has a small DataFrame API. Most relational operations use DuckDB SQL within each partition.

### Load data

- `read_parquet()` reads Parquet files
- `read_csv()` and `read_json()` read files with a supplied schema
- `from_items()` creates a dataset from Python objects
- `from_pandas()` and `from_arrow()` create a dataset from an in-memory table

### Transform rows

- `map()` selects columns, calculates expressions or applies a Python function to each row
- `flat_map()` turns each input row into multiple output rows, using SQL or Python
- `filter()` keeps rows matching a SQL expression or Python predicate
- `map_batches()` applies a Python function to batches represented as Arrow tables
- `limit()` restricts the total number of output rows

For example:

```python
df = df.filter("amount > 0")
df = df.map("customer_id, amount * 1.15 AS amount_with_tax")
```

SQL expressions can use registered Python UDFs and DuckDB extensions.

### Partition and order data

- `repartition()` distributes files, divides row ranges, hash-shuffles by keys or shuffles using existing bucket IDs
- `random_shuffle()` randomly redistributes rows and shuffles their order
- `partial_sort()` sorts within each partition, not globally

### Run SQL

`sp.partial_sql(query, *inputs)` exposes DuckDB SQL for operations such as joins, grouping and aggregation, `DISTINCT`, window functions and SQL unions. Smallpond has no dedicated high-level `.join()` or `.groupby()` methods; express those operations in SQL.

`partial_sql()` runs independently on each partition. Smallpond does not automatically plan distributed joins, aggregations or global sorts. You must arrange the partitions and any final combining steps yourself.

### Write or collect results

- `write_parquet()` executes and writes output, blocking until complete
- `write_parquet_lazy()` constructs a write operation for later execution
- `count()` returns the total row count
- `take(n)` and `take_all()` collect rows into Python
- `to_pandas()` and `to_arrow()` collect results into one local table

The collection methods require enough memory on the collecting process.

### Control execution

Transformations are lazy. Execution controls include:

- `compute()` executes the pipeline
- `sp.wait(...)` executes and waits for multiple outputs
- `is_computed()` checks completion
- `recompute()` requests recomputation rather than reuse of saved results

The lower-level node API also supports custom Python, Arrow and pandas processing, unions, partition consolidation and custom partitioners.

Sources: [DataFrame implementation](https://github.com/deepseek-ai/smallpond/blob/52ecc5e45535c7448f848bcb45b0da00d9484f81/smallpond/dataframe.py) and [lower-level operators](https://github.com/deepseek-ai/smallpond/blob/52ecc5e45535c7448f848bcb45b0da00d9484f81/smallpond/logical/node.py).
