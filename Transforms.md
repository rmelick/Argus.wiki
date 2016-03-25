
Metric query grammar includes a wide variety of utility transforms.  These transforms can take as their input time series data, either as the result of a metric query or of another transform.  Transforms may also require constants as parameters.  Constant values are specified by a ‘$’ prefix.

In the syntax examples in this reference a, the <time_series> token represents the result of either a <time_series> or a <transform>.  All metric queries and transforms are multiple input multiple output, however they may return one or more time series in the result set, depending on the behaviour of specific transforms.

#### ABOVE
Culls all input metrics whose set of data point values, when evaluated, are not above the numerical limit. Type indicates the type of evaluation to perform. Must be one of 'avg', 'min', 'max', 'recent'. All evaluation types consider all data points for a metric with the exception of 'recent' which only evaluates the most recent data point in the series. If the type is not specified, ‘avg’ is used.

```java
ABOVE(<time_series>[,<time_series>]*,<limit>,<type>)
ABOVE(<time_series>[,<time_series>]*,<limit>)
```

##### Example 1: 
```java
ABOVE(-1d:scope:metric:avg:4h-avg, $0.5, $avg)
```
Input
```javascript
{
  "scope": "scope",
  "metric": "metric",
  "tags": {},
  "namespace": null,
  "datapoints": {
    "1444377600000": "0",
    "1444392000000": "0",
    "1444406400000": "0",
    "1444420800000": "0",
    "1444435200000": "0",
    "1444449600000": "0"
  }
}
```
Output
```javascript 
[]
```

##### Example 2: 
```java
ABOVE(-1d:scope:metric:avg:4h-avg, $0.5)
```
Input
```javascript
{
  "scope": "scope",
  "metric": "metric",
  "tags": {},
  "namespace": null,
  "datapoints": {
    "1444377600000": "1",
    "1444392000000": "1",
    "1444406400000": "1",
    "1444420800000": "1",
    "1444435200000": "1",
    "1444449600000": "1"
  }
}
```
Output
```javascript
{
  "scope": "scope",
  "metric": "metric",
  "tags": {},
  "namespace": null,
  "datapoints": {
    "1444377600000": "1",
    "1444392000000": "1",
    "1444406400000": "1",
    "1444420800000": "1",
    "1444435200000": "1",
    "1444449600000": "1"
  }
}
```

##### Example 3:
```java
ABOVE(-1d:scope:metric:avg:4h-avg, $0.5, $recent)
```
Input
```javascript
{
  "scope": "scope",
  "metric": "metric",
  "tags": {},
  "namespace": null,
  "datapoints": {
    "1444377600000": "0",
    "1444392000000": "0",
    "1444406400000": "0",
    "1444420800000": "0",
    "1444435200000": "0",
    "1444449600000": "1"
  }
}
```
Output
```javascript
{
  "scope": "scope",
  "metric": "metric",
  "tags": {},
  "namespace": null,
  "datapoints": {
    "1444377600000": "0",
    "1444392000000": "0",
    "1444406400000": "0",
    "1444420800000": "0",
    "1444435200000": "0",
    "1444449600000": "1"
  }
}
```