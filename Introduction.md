The current incremental-index implementation is based on Java’s `ConcurrentSkipList` (CSL). CSL’s metadata overhead is linear in the number of the KV-pairs in the map. For typical Incremental-Index sizes (e.g., the current flush threshold is 1M rows), this overhead is millions of Java metadata objects just for internal CSL use. Our experiments show that Java GC requires roughly 2x memory compared to the raw data size to achieve reasonable ingestion speed. In addition, a multi-dimensional key might include many small objects that increase the memory overhead even further. Furthermore, this large number of objects also incur longer GC pauses as there are many long-living objects to traverse. This problem is elevated by the new indexer service (`Indexer`) that ingests each index through a dedicated writer thread instead of a separated Peon process for each incremental-index.

We suggest a high-performance, memory-efficient implementation of the `IncrementalIndex` API for indexing tasks (either `Peon` or `Indexer` services). The implementation (`OakIncrementalIndex`) is based on Oak ([github.com/yahoo/Oak](https://github.com/yahoo/Oak)) [1] - an open-source library by Yahoo Research (Verizon Media Group) that provides a scalable concurrent ordered off-heap map in Java, named `OakMap`. The Oak-based incremental index is significantly lower memory footprint and is more scalable with the number of CPU cores than the existing implementations (on-heap and off-heap indexes based on Java’s `ConcurrentSkipList`). System-level benchmarks demonstrate faster ingestion rates with the same memory budget or similar ingestion rates with a smaller memory budget (the deployment can be therefore tuned either towards the speed or towards the cost). Query latencies are either comparable to or faster than the legacy. 

The Oak-based IncrementalIndex aligns particularly well with the new multithreaded Indexer architecture, which ingests multiple indexes in parallel within a single JVM for better use of RAM. The Indexer service ingests each index through a dedicated writer thread. The Oak-based index could shine even better if the future generation of indexing services chooses the multi-writer approach. 

We have a robust PoC implementation of Oak-based IncrementalIndex (passing all unit tests and stress tests), which we are interested in contributing to Druid in one or more drops. The role of this git issue is to serve as an umbrella for community discussion and ensuing PR’s. The code modification can be viewed in PR#TBD.

OakMap stores all data (keys and values) off-heap, and requires two orders-of-magnitude less on-heap metadata objects. All in all, the on-heap metadata overhead in OakMap is less than 2% in typical use cases, rendering near-optimal RAM utilization and negligible GC overhead. 

Note that OakMap introduces an extra data copy in every code path (to off-heap buffers upon ingestion, and from off-heap buffers upon queries). However, it mitigates this overhead through (1) GC elimination, and (2) optimized zero-copy (ZC) API, which allows in-place updates and selective retrieval of data. OakMap has simple built-in memory management, which allocates and releases system memory on behalf of the application. This blends well with Druid’s memory usage pattern, as IncrementalIndex monotonically grows until the flush to disk, and is released in bulk once the flush is complete. 

#### Limitations

It is possible that for some workloads, the on-heap implementation will have better performance (albeit consuming more RAM) compared to Oak implementation.
For that, we added an ingestion configuration that allows the user to select the preferred incremental index implementation (on-heap, off-heap, or Oak).
```json
{
  "spec": {
    ...
    "tuningConfig": {
      ...
      "incrementalIndexType": "oak / onheap / offheap",
      ...
    }
  }
}
```

#### Resources
[1] Oak: a Scalable Off-Heap Allocated Key-Value Map. ACM Conference on Principles and Practices of Parallel Programming (PPoPP) ‘2020. 
