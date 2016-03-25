
Metric query grammar includes a wide variety of utility transforms.  These transforms can take as their input time series data, either as the result of a metric query or of another transform.  Transforms may also require constants as parameters.  Constant values are specified by a ‘$’ prefix.

In the syntax examples in this reference a, the <time_series> token represents the result of either a <time_series> or a <transform>.  All metric queries and transforms are multiple input multiple output, however they may return one or more time series in the result set, depending on the behaviour of specific transforms.

* [ABOVE](#1-above)
* [ABSOLUTE](#2-absolute)
* [ALIAS](#3-alias)
* [AVERAGE](#4-average)
* [BELOW](#5-below)
* [COUNT](#6-count)
* [CULL_ABOVE](#7-cull_above)
* [CULL_BELOW](#8-cull_below)
* [DERIVATIVE](#9-derivative)
* [DEVIATION](#10-deviation)
* [DIFF](#11-diff)
* [DIFF_V](#12-diff_v)
* [DIVIDE](#13-divide)
* [DIVIDE_V](#14-divide_v)
* [DOWNSAMPLE](#15-downsample)
* [EXCLUDE](#16-exclude)
* [FILL](#17-fill)
* [FILL_CALCULATE](#18-fill_calculate)
* [GROUP](#19-group)
* [HIGHEST](#20-highest)
* [INCLUDE](#21-include)
* [INTEGRAL](#22-integral)
* [JOIN](#23-join)
* [LIMIT](#24-limit)
* [LOG](#25-log)
* [LOWEST](#26-lowest)
* [MAX](#27-max)
* [MIN](#28-min)
* [MOVING](#29-moving)
* [NORMALIZE](#30-normalize)
* [NORMALIZE_V](#31-normalize_v)
* [PERCENTILE](#32-percentile)
* [PROPAGATE](#33-propagate)
* [RANGE](#34-range)
* [SCALE](#35-scale)
* [SCALE_V](#36-scale_v)
* [SHIFT](#37-shift)
* [SORT](#38-sort)
* [SUM](#39-sum)
* [SUM_V](#40-sum_v)
* [UNION](#41-union)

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