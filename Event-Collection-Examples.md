[Examples & Screencasts](Code-Examples-&-Screencasts)
***

# Argus Web
**_Collection of metric data is not supported within the web interface, only the web_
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