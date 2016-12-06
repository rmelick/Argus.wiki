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

# Curl  
This simple example uses curl to retrieve data for the given expression
over the trailing day.

```bash
#!/bin/bash
BASEURL=https://argus.mycompany.com/argusws
curl -c .cookiejar -b .cookiejar -H "Content-Type: application/json" \
    -X POST -d '{"username":"aUsername","password":"aPassword"}' \
    $BASEURL/auth/login
curl -c .cookiejar -b .cookiejar \
    $BASEURL/metrics?expression=-1d:TestScope:TestMetric:sum
curl -c .cookiejar -b .cookiejar $BASEURL/auth/logout
```