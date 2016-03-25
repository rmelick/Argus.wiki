
Metric query grammar includes a wide variety of utility transforms.  These transforms can take as their input time series data, either as the result of a metric query or of another transform.  Transforms may also require constants as parameters.  Constant values are specified by a ‘$’ prefix.

In the syntax examples in this reference a, the <time_series> token represents the result of either a <time_series> or a <transform>.  All metric queries and transforms are multiple input multiple output, however they may return one or more time series in the result set, depending on the behaviour of specific transforms.

