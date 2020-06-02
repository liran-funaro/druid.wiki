The current on-heap incremental-index implementation (`OnHeapIncrementalIndex` that is based on Java’s `ConcurrentSkipList`) suffers from poor memory utilization and sub-optimal performance due to the Java GC mechanism. In some ingestion scenarios, we observed 200% memory overhead and 70% runtime overhead that is attributed to GC mechanism.
This is mainly due to the large number of metadata objects created by Java's `ConcurrentSkipList` (CSL).

For that, We implemented an alternative incremental-index (`OakIncrementalIndex`) that has two main attributes that are different from the current implementations:

1. It stores both **keys** and **values** off-heap (as opposed to the off-heap implementation that stores only the **values** off-heap).
2. It is based on [`OakMap`](https://github.com/yahoo/Oak) [1] instead of Java’s `ConcurrentSkipList` (CSL).

These two changes significantly reduce the number of heap-objects and thus decrease dramatically the GC's memory and performance overhead.

Our implementation (`OakIncrementalIndex`) instantiates a sub-linear number of objects with respect to the number of rows in the incremental-index, as opposed to a linear number of metadata objects that are instantiated by CSL.
For typical Incremental-Index sizes (e.g., the current flush threshold is 1M rows), this overhead is millions of Java metadata objects just for internal CSL use.
In addition, an on-heap multi-dimensional key might include many small objects that increase the memory overhead even further, as opposed to `OakIncrementalIndex` that needs only one buffer object for many multi-dimensional keys.

Our experiments show that when using `OnHeapIncrementalIndex` and `OffHeapIncrementalIndex`, Java GC requires roughly 200% memory compared to the raw data size to achieve reasonable ingestion speed.
Furthermore, this large number of objects also incur longer GC pauses (about 40% of the runtime in our experiments) as there are many long-living objects to traverse.
`OakIncrementalIndex` has only 2% memory overhead and negligible GC runtime overhead, yielding almost 33% of the memory usage and 60% of the runtime (1.7x ingestion throughput) compared to the on-heap and off-heap implementations.

We evaluated `OakIncrementalIndex` with comparison to `OnHeapIncrementalIndex` and `OffHeapIncrementalIndex` via system-level experiments and component-level benchmarks. 
The experimental setup and the results are depicted [here](Evaluation).