[User Guide](User Guide) | [Data Model](Data Model)
***

The Batch object encapsulates metadata about a set of queries and wraps an array of Metric entities.

| Field Name | Type | Description 
| --- | --- | ---
| status | int | Status of the batch -- default statuses are queued, processing, done, and errored 
| ttl | int | Time for the finished results to live after the entire batch is evaluated
| createdDate | long | Timestamp at which the dashboard was created 
| ownerName | string | Principal owner of the batch
| queries | object[] | The individuals queries of the batch. Contains expression, metric entity after evaluation, and error message if the query failed. 

###### Example: Dashboard Entity

```javascript
{
  "status": "error",
  "ttl": 1800,
  "createdDate": 1469557798435,
  "ownerName": "a",
  "queries": [
    {
      "expression": "-1m:argus.jvm:thread.used:sum",
      "result": {
        "query": {
          "aggregator": "SUM",
          "metric": "thread.used",
          "tags": {},
          "endTimestamp": 1469557798595,
          "startTimestamp": 1469557738000,
          "scope": "argus.jvm"
        },
        "displayName": null,
        "units": "count",
        "metric": "thread.used",
        "datapoints": {
          "1469557740000": "42.0"
        },
        "scope": "argus.jvm",
        "namespace": null,
        "uid": "00033C0000010094840000040094060000080093EC",
        "tags": {}
      },
      "message": null
    },
    {
      "expression": "3h:argus.jvm:thread.used:sum",
      "result": null,
      "message": "com.salesforce.dva.argus.service.metric.ParseException: ... "
    }
  ]
}

```