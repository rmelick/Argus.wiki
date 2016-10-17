[Examples & Screencasts](Code-Examples-&-Screencasts)
***

# Argus Web
This example illustrates how to display event annotations alongside metrics within your 
dashboards.  The use of the `ag-flags` element containing an annotation query, will retrieve
the events of interest to display on your chart.

<kbd>![](https://raw.githubusercontent.com/wiki/SalesforceEng/Argus/images/eventquery.gif)</kbd>

# Argus SDK  
This simple example illustrates how to retrieve annotations.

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
        "-1d:TestScope:TestMetric{TestTag=TagValue}:TestType:TestUser"
    });
    List<Annotation> result = service.getAnnotationService().getAnnotations(expressions);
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
    $BASEURL/annotations?expression=-1d:TestScope:TestMetric{TestTag=TestValue}:TestType
curl -c .cookiejar -b .cookiejar $BASEURL/auth/logout
```