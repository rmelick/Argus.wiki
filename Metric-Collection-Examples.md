[Examples & Screencasts](Code-Examples-&-Screencasts)
***

# Argus Web
**_Collection of metric data is not supported within the web interface, only the web_
_services._**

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

# Curl  
This simple example uses curl to post a single metric having a single datapoint.

```bash
#!/bin/bash
payload='[  
   {  
      "scope":"TestScope",
      "metric":"TestMetric",
      "tags":{  
         "TestTag":"TagValue"
      },
      "datapoints":{  
         "1476422377000":"4364764952043520"
      }
   }
]'

curl -c .cookiejar -b .cookiejar -H "Content-Type: application/json" \
    -X POST -d '{"username":"aUsername","password":"aPassword"}' \
    https://argus.mycompany.com/argusws/auth/login
curl -c .cookiejar -b .cookiejar -H "Content-Type: application/json" \
    -X POST -d "$payload" \
    https://argus.mycompany.com/argusws/collection/metrics
curl -c .cookiejar -b .cookiejar https://argus.mycompany.com/argusws/auth/logout
```