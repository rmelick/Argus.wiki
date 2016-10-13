[Examples & Screencasts](Code-Examples-&-Screencasts)
***

# Argus SDK  
This simple example prints out the number of data points posted by the user
over the trailing hour.  All warden policies have a corresponding time series.
Substitute the policy name in the metric field of the expression for the 
policy to be inspected.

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
        "-1h:argus.custom:warden.datapoints_per_hour{user=aUsername,host=*}:sum:1h-sum"
    });
    List<Metric> result = service.getMetricService().getMetrics(expressions);
    System.out.println(MessageFormat.format(
            "aUsername posted {0} datapoints last hour.", 
            result.get(0).getDatapoints().values().iterator().next()
    ));
    service.getAuthService().logout();
}
```