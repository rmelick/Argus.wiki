[Examples & Screencasts](Code-Examples-&-Screencasts)
***

# Argus SDK  
This simple example illustrates how to post metrics.  The actual metric objects being
posted in this example are returned as the result of the `createMetricObjects` method
and not explicitly shown here.

```Java
int maxConnections = 10;
try (
    ArgusService service = ArgusService.getInstance(
      "https://argus.mycompany.com/argusws",
      maxConnections)
) {
    service.getAuthService().login("aUsername", "aPassword");
    List<Metric> metrics = createMetricObjects();
    PutResult result = service.getMetricService().putMetrics(metrics);
    System.out.println(
      MessageFormat.format(
              "Succeeded: {0}, Failed: {1}.",
              result.getSuccessCount(),
              result.getFailCount()
      )
    );
    service.getAuthService().logout();
}
```