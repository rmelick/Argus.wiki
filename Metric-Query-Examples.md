[Examples & Screencasts](Code-Examples-&-Screencasts)
***

# Argus Web
This short screencast demonstrates how to perform a simple metric query using the discovery
lookup.

<kbd>![](https://raw.githubusercontent.com/wiki/SalesforceEng/Argus/images/metricquery.gif)</kbd>

# Argus SDK  
This simple example illustrates how to retrieve metrics.

```Java
int maxConnections = 10;
try (
    ArgusService service = ArgusService.getInstance(
      "https://argus.mycompany.com/argusws",
      maxConnections)
) {
    service.getAuthService().login("aUsername", "aPassword");
    List<String> expressions = Arrays.asList(
      new String[] {
        "-1d:TestScope:TestMetric:TestNamespace{TestTag=TagValue}:sum"
    });
    List<Metric> result = service.getMetricService().getMetrics(expressions);
    service.getAuthService().logout();
}
```