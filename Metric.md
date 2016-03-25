### Metric

| Name | Type | Description 
| --- | --- | ---
| scope | string | The scope of the metric. 
| metric | string | The name of the time series metric. 
| tags | map\<string, string\> | A map of tag key value pairs for the metric. 
| namespace | string | The namespace for the metric.  If null, then the metric belongs to the global namespace. 
| datapoints | map\<long, string\> | A map of epoch timestamps and their corresponding metric values.

#### Example Metric Entity:

```javascript
{
  "scope": "argus.jvm",
  "metric": "file.descriptor.open",
  "tags": {
    "host": "perfeng-tools4-1-sfm.ops.sfdc.net"
  },
  "namespace": null,
  "datapoints": {
    "1446850980000": "171.0",
    "1446851040000": "174.0",
  }
}
```