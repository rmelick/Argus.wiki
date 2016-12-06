[User Guide](User Guide) | [Data Model](Data Model)
***

| Field Name | Type | Description 
| --- | --- | ---
| scope | string | Scope of the metric object 
| metric | string | Name of the time-series metric 
| tags | map\<string,string\> | Additional information in the form of tag-key value pairs 
| namespace | string | Namespace for the metric
| datapoints | map\<long,string\> | Timestamps and their corresponding metric values

###### Example: Metric Entity

```javascript
{
  "scope": "argus.jvm",
  "metric": "file.descriptor.open",
  "tags": {
    "host": "perfeng-tools4-1-sfm.ops.sfdc.net"
  },
  "namespace": null,
  "datapoints": {
    1446850980000: "171.0",
    1446851040000: "174.0",
  }
}
```