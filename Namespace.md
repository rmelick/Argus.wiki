### Namespace

The Namespace object encapsulates information about a namespace which can be used to segregate groups of metrics.

| Name | Type | Description 
| --- | --- | ---
| id | bigint | The unique ID of the dashboard object. 
| createdById | bigint | The unique ID of the principal who created the dashboard. 
| createdDate | long | The epoch timestamp at which the dashboard was created. 
| modifiedById | bigint | The unique ID of the principal who last modified the dashboard. 
| modifiedDate | long | The epoch timestamp at which the dashboard was last modified. 
| qualifier | string | The namespace name. 
| usernames | string[] | The principal users authorized to use the namespace. 

#### Example Namespace Entity:

```javascript
{
  "id": 298122,
  "createdById": 101260,
  "createdDate": 1447025129812,
  "modifiedById": 101260,
  "modifiedDate": 1447025129812,
  "qualifier": "bhinavs_namespace",
  "usernames": [
    "bhinav.sura"
  ]
}
```