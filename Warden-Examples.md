[Examples & Screencasts](Code-Examples-&-Screencasts)
***

# Argus SDK  
This simple example prints out the number of data points posted by the user
over the trailing hour.  It also prints all the policy infractions incurred
by the user for the trailing hour.  All warden policies have a corresponding
time series.  Substitute the policy name in the metric field of the expression 
for the policy to be inspected.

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
        "-1h:argus.custom:warden.datapoints_per_hour{user=aUsername}:sum:1h-sum"
    });
    List<Metric> result = service.getMetricService().getMetrics(expressions);
    System.out.println(MessageFormat.format(
            "aUsername posted {0} datapoints last hour", 
            result.get(0).getDatapoints().values().iterator().next()
    ));
    
    expressions = Arrays.asList(
      new String[] {
        "-1d:argus.core:triggers.warden{user=aUsername}:ALERT"
    });
    List<Annotation> events = service.getAnnotationService().getAnnotations(expressions);
    System.out.println(MessageFormat.format(
            "Warden infractions for aUsername:\n{0}", 
            Arrays.toString(events.toArray())
    ));    
    service.getAuthService().logout();
}
```