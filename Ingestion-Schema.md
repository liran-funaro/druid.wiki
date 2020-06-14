#### Example of ingestion schema (JSON) for 8 workers using Oak incremental-index:

```json
{
  "type": "index_parallel",
  "spec": {
    "dataSchema": {
      "dataSource": "basic",
      "timestampSpec": {
        "column": "time",
        "format": "auto"
      },
      "dimensionsSpec": {
        "dimensions": [
          "dimSequential",
          "dimZipf",
          "dimUniform",
          "dimSequentialHalfNull",
          "dimMultivalEnumerated",
          "dimMultivalEnumerated2",
          "dimMultivalSequentialWithNulls",
          "dimHyperUnique",
          "dimNull"
        ]
      },
      "metricsSpec": [
        {
          "type": "count",
          "name": "count"
        },
        {
          "type": "longSum",
          "name": "sumLongSequential",
          "fieldName": "metLongSequential"
        },
        {
          "type": "longMax",
          "name": "maxLongUniform",
          "fieldName": "metLongUniform"
        },
        {
          "type": "doubleSum",
          "name": "sumFloatNormal",
          "fieldName": "metFloatNormal"
        },
        {
          "type": "doubleMin",
          "name": "minFloatZipf",
          "fieldName": "metFloatZipf"
        },
        {
          "type": "hyperUnique",
          "name": "hyper",
          "fieldName": "dimHyperUnique"
        }
      ],
      "granularitySpec": {
        "type": "uniform",
        "segmentGranularity": "all",
        "intervals": [
          "2000-01-01T00:00:00.000Z/2010-01-01T00:00:00.000Z"
        ],
        "rollup": false
      }
    },
    "ioConfig": {
      "type": "index_parallel",
      "inputFormat" :  {
        "type": "tsv",
        "delimiter": "\t",
        "listDelimiter": ";",
        "columns": [
          "time",
          "dimSequential",
          "dimZipf",
          "dimUniform",
          "dimSequentialHalfNull",
          "dimMultivalEnumerated",
          "dimMultivalEnumerated2",
          "dimMultivalSequentialWithNulls",
          "dimHyperUnique",
          "dimNull",
          "metLongSequential",
          "metLongUniform",
          "metFloatNormal",
          "metFloatZipf"
        ],
        "hasHeaderRow": false,
        "findColumnsFromHeader": false,
        "skipHeaderRows": 0
      },
      "inputSource": {
        "type": "local",
        "baseDir": "",
        "filter": ""
      },
      "appendToExisting": false
    },
    "tuningConfig": {
      "type": "index_parallel",
      "incrementalIndexType": "oak",
      "maxRowsInMemory": 1000000,
      "maxBytesInMemory": 1610612768,
      "maxNumConcurrentSubTasks": 8,
      "maxRetry": 0,
      "partitionsSpec": {
        "type": "dynamic",
        "maxRowsPerSegment": 500000000,
        "maxTotalRows": 60000001
      },
      "splitHintSpec": {
        "type": "maxSize",
        "maxSplitSize": 268435456
      }
    }
  }
}
```