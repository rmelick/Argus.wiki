[Examples & Screencasts](Code-Examples-&-Screencasts)
***

# Argus Web
This short screencast demonstrates how to login and logout of Argus using the web interface.

<kbd>![](https://raw.githubusercontent.com/wiki/SalesforceEng/Argus/images/login.gif)</kbd>

# Argus SDK  
This simple example instantiates an instance of the Argus service and performs a login and logout.

```Java
int maxConnections = 10;
try (
    ArgusService service = ArgusService.getInstance(
      "https://argus.mycompany.com/argusws",
      maxConnections)
) {
    service.getAuthService().login("aUsername", "aPassword");
    /* perform some other service operations */
    service.getAuthService().logout();
}
```

# Curl  
This simple example uses curl to perform a login and logout directly against the web services.  Note the use of
the cookie jar option.  Once authenticated, subsequent calls should re-use the session cookie obtained via the
login method.

```bash
#!/bin/bash
curl -c .cookiejar -b .cookiejar -H "Content-Type: application/json" \
    -X POST -d '{"username":"aUsername","password":"aPassword"}' \
    https://argus.mycompany.com/argusws/auth/login
# perform some other service operations */
curl -c .cookiejar -b .cookiejar https://argus.mycompany.com/argusws/auth/logout
```