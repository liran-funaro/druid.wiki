The user may choose which incremental-index implementation to use, depending on its needs.
Different workloads may benefit Oak implementation, but some workloads may perform better with the on-heap implementation (albeit it consuming more RAM compared to Oak implementation).

We added an ingestion configuration that allows the user to select the preferred incremental index implementation (on-heap, off-heap, or oak).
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