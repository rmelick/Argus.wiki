[Examples & Screencasts](Code-Examples-&-Screencasts)
***

# Argus Web
**_Collection of event data is not supported within the web interface, only the web_
_services._**

# Argus SDK  
This simple example illustrates how to post annotations.  The actual annotation objects being
posted in this example are returned as the result of the `createAnnotationObjects` method
and not explicitly shown here.

```Java
int maxConnections = 10;
try (
    ArgusService service = ArgusService.getInstance(
      "https://argus.mycompany.com/argusws",
      maxConnections)
) {
    service.getAuthService().login("aUsername", "aPassword");
    List<Annotation> annotations = createAnnotationObjects();
    PutResult result = service.getAnnotationService().putAnnotations(annotations);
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
This simple example uses curl to post a single event.

```bash
#!/bin/bash
BASEURL=https://argus.mycompany.com/argusws
payload='[{
  "scope": "TestScope",
  "metric": "TestMetric",
  "tags": {
    "TestTag": "TestValue"
  },
  "source": "TestSource",
  "id": "TestID-0001",
  "timestamp": 1476490800000,
  "type": "TestType",
  "fields": {
    "Event Name": "TestName",
    "Notification Name": "TestNotification",
    "Trigger Name": "TestTrigger",
    "user": "aUsername",
    "Notification status": "TestStatus"
  }
}]'

curl -c .cookiejar -b .cookiejar -H "Content-Type: application/json" \
    -X POST -d '{"username":"aUsername","password":"aPassword"}' \
    $BASEURL/auth/login
curl -c .cookiejar -b .cookiejar -H "Content-Type: application/json" \
    -X POST -d "$payload" \
    $BASEURL/collection/annotations
curl -c .cookiejar -b .cookiejar $BASEURL/auth/logout
```