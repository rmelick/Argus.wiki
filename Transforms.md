
Metric query grammar includes a wide variety of utility transforms.  These transforms can take as their input time series data, either as the result of a metric query or of another transform.  Transforms may also require constants as parameters.  Constant values are specified by a ‘$’ prefix.

In the syntax examples in this reference a, the <time_series> token represents the result of either a <time_series> or a <transform>.  All metric queries and transforms are multiple input multiple output, however they may return one or more time series in the result set, depending on the behaviour of specific transforms.

* [ABOVE](#1-above)
* [ABSOLUTE](#2-absolute)
* [ALIAS](#3-alias)
* [AVERAGE](#4-average)
* [BELOW](#5-below)
* [COUNT](#6-count)
* [CULL_ABOVE](#7-cull_above)
* [CULL_BELOW](CULL_BELOW)
* [DERIVATIVE](DERIVATIVE)
* [DEVIATION](DEVIATION)
* [DIFF](DIFF)
* [DIFF_V](DIFF_V)
* [DIVIDE](DIVIDE)
* [DIVIDE_V](DIVIDE_V)
* [DOWNSAMPLE](DOWNSAMPLE)
* [EXCLUDE](EXCLUDE)
* [FILL](FILL)
* [FILL_CALCULATE](FILL_CALCULATE)
* [GROUP](GROUP)
* [HIGHEST](HIGHEST)
* [INCLUDE](INCLUDE)
* [INTEGRAL](INTEGRAL)
* [JOIN](JOIN)
* [LIMIT](LIMIT)
* [LOG](LOG)
* [LOWEST](LOWEST)
* [MAX](MAX)
* [MIN](MIN)
* [MOVING](MOVING)
* [NORMALIZE](NORMALIZE)
* [NORMALIZE_V](NORMALIZE_V)
* [PERCENTILE](PERCENTILE)
* [PROPAGATE](PROPAGATE)
* [RANGE](RANGE)
* [SCALE](SCALE)
* [SCALE_V](SCALE_V)
* [SHIFT](SHIFT)
* [SORT](SORT)
* [SUM](SUM)
* [SUM_V](SUM_V)
* [UNION](UNION)

#### 1. ABOVE
Culls all input metrics whose set of data point values, when evaluated, are not above the numerical limit. Type indicates the type of evaluation to perform. Must be one of 'avg', 'min', 'max', 'recent'. All evaluation types consider all data points for a metric with the exception of 'recent' which only evaluates the most recent data point in the series. If the type is not specified, ‘avg’ is used.

```java
ABOVE(<time_series>[,<time_series>]*,<limit>,<type>)
ABOVE(<time_series>[,<time_series>]*,<limit>)
```

##### `Example 1: ABOVE(-1d:scope:metric:avg:4h-avg, $0.5, $avg)`
```javascript
Input:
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

Output:
[]
```

##### `Example 2: ABOVE(-1d:scope:metric:avg:4h-avg, $0.5)`
```javascript
Input:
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

Output:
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

##### `Example 3: ABOVE(-1d:scope:metric:avg:4h-avg, $0.5, $recent)`
```javascript
Input:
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

Output:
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

#### 2. ABSOLUTE