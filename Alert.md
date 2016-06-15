[User Guide](User Guide) | [Data Model](Data Model)
***
The Alert object encapsulates information used to evaluate time series for various triggering conditions and to send notification.

| Name | Type | Description
| --- | --- | --- 
| id | bigint | The unique ID of the alert object.
| createdById | bigint | The unique ID of the principal who created the alert.
| createdDate |long | The epoch timestamp at which the alert was created.
| modifiedById | bigint | The unique ID of the principal who last modified the alert.
| modifiedDate | long | The epoch timestamp at which the alert was last modified.
| name | string | The name of the alert.
| expression | string | The metric expression to evaluate trigger conditions against.
| cronEntry | string | The CRON schedule with which to evaluate the alert.
| enabled | boolean | Indicates whether the alert is enabled for evaluation.
| missingDataNotificationEnabled | boolean | Indicates whether the owner should be notified if the metric expression to evaluate doesn’t contain any data.  This type | of notification cannot be put on cooldown.
| notificationIds | bigint[] | The unique IDs of the notification objects associated with this alert.
| triggerIds | bigint[] | The unique IDs of the trigger objects associated with this alert.
| ownerName | string | The name of the owner of the alert.

#### Example Alert Entity:
```javascript
{
  "id": 100868,
  "createdById": 1,
  "createdDate": 1422483200579,
  "modifiedById": 1,
  "modifiedDate": 1444405128804,
  "name": "P95TRUST Alert",
  "expression": "-24h:myhost.dc0:p95trust:max",
  "cronEntry": "*/15 * * * *",
  "enabled": true,
  "missingDataNotificationEnabled": false,
  "notificationsIds": [
    100870
  ],
  "triggersIds": [
    100869
  ],
  "ownerName": "admin"
}
```
