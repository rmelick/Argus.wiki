[Examples & Screencasts](Code-Examples-&-Screencasts)
***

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