[Examples & Screencasts](Code-Examples-&-Screencasts)
***

# Argus Web
This example illustrates how to create an alert and specify the expression to evaluate.

<kbd>![](https://raw.githubusercontent.com/wiki/SalesforceEng/Argus/images/alert.gif)</kbd>

This example illustrates how to create a trigger for the alert from the previous example.

<kbd>![](https://raw.githubusercontent.com/wiki/SalesforceEng/Argus/images/trigger.gif)</kbd>

This example illustrates how to create an email notification and associate it with the trigger
from the previous example.

<kbd>![](https://raw.githubusercontent.com/wiki/SalesforceEng/Argus/images/notification.gif)</kbd>

# Argus SDK  
This simple example illustrates how to create a new alert, trigger and notifier.
Alerts can have one or more notifiers and one or more triggers with a many to
many mapping between the two.  Take note of the call to the `linkTrigger` method. 

```Java
int maxConnections = 10;
try (
    ArgusService service = ArgusService.getInstance(
      "https://argus.mycompany.com/argusws",
      maxConnections)
) {
    service.getAuthService().login("aUsername", "aPassword");
    Alert alert = new Alert();
    alert.setName("TestName");
    alert.setCronEntry("*/15 * * * *");
    alert.setExpression("-1d:TestScope:TestMetric:TestNamespace{TestTag=TagValue}:sum");
    alert = service.getAlertService().createAlert(alert);
    Trigger trigger = new Trigger();
    trigger.setName("TestName");
    trigger.setInertia(300000L);
    trigger.setThreshold(100.0);
    trigger.setType("GREATER_THAN");
    trigger = service.getAlertService().createTrigger(alert.getId(), trigger).get(0);
    Notification notifier = new Notification();
    notifier.setCooldownExpiration(3600000L);
    notifier.setNotifierName("com.salesforce.dva.argus.service.alert.notifier.EmailNotifier");
    notifier.setName("TestName");
    notifier.setSubscriptions(Arrays.asList(new String[]{"user@mycompany.com"}));
    notifier = service.getAlertService().createNotification(alert.getId(), notifier).get(0);
    service.getAlertService().linkTrigger(alert.getId(), notifier.getId(), trigger.getId());
    service.getAuthService().logout();
}
```

# Curl  
This simple example uses curl to create an alert, trigger and notification.

```bash
#!/bin/bash
BASEURL=https://argus.mycompany.com/argusws
###################
# Create the alert
###################
alertJS="{
  \"name\": \"TestAlert\",
  \"expression\": \"-10m:TestScope:TestMetric:min\",
  \"cronEntry\": \"*/5 * * * *\",
  \"enabled\": false,
  \"missingDataNotificationEnabled\": true
}"
curl -c .cookiejar -b .cookiejar -H "Content-Type: application/json" \
    -X POST -d '{"username":"aUsername","password":"aPassword"}' \
    $BASEURL/auth/login
ALERT=`curl -c .cookiejar -b .cookiejar -H "Content-Type: application/json" \
    -X POST -d "$alertJS" \
    $BASEURL/alerts`
ALERTID=`echo $ALERT | sed -n 's/{"id":\([[:digit:]]*\),.*/\1/'p`

###################
# Create a trigger
###################
triggerJS="{
  \"type\": \"NOT_EQUAL\",
  \"name\": \"TestTrigger\",
  \"threshold\": 1,
  \"inertia\": 0,
  \"alertId\" : $ALERTID
}"
TRIGGER=`curl -c .cookiejar -b .cookiejar -H "Content-Type: application/json" \
    -X POST -d "$triggerJS" \
    $BASEURL/alerts/$ALERTID/triggers`
TRIGGERID=`echo $TRIGGER | sed -n 's/\[{"id":\([[:digit:]]*\),.*/\1/'p`

###################
# Create a notification
###################
notificationJS="{
  \"name\": \"TestNotificaiton\",
  \"notifierName\": \"com.salesforce.dva.argus.service.alert.notifier.EmailNotifier\",
  \"subscriptions\": [\"me@mycompany.com\"],
  \"metricsToAnnotate\": [],
  \"cooldownPeriod\": 300000,
  \"alertId\" : $ALERTID
}"
NOTIFICATION=`curl -c .cookiejar -b .cookiejar -H "Content-Type: application/json" \
    -X POST -d "$notificationJS" \
    $BASEURL/alerts/$ALERTID/notifications`
NOTIFICATIONID=`echo $NOTIFICATION | sed -n 's/\[{"id":\([[:digit:]]*\),.*/\1/'p`

###################
# Link the notification to the trigger
###################
curl -c .cookiejar -b .cookiejar -X POST \
    $BASEURL/alerts/$ALERTID/notifications/$NOTIFICATIONID/triggers/$TRIGGERID

curl -c .cookiejar -b .cookiejar $BASEURL/auth/logout
```