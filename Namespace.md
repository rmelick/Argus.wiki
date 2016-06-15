[User Guide](User Guide) | [Data Model](Data Model)
***

A namespace object encapsulates information about a namespace which can be used to segregate groups of metrics.

| Field Name | Type | Description 
| --- | --- | ---
| id | bigint | ID of the dashboard object 
| createdById | bigint | ID of the principal who created the dashboard 
| createdDate | long | Timestamp at which the dashboard was created 
| modifiedById | bigint | ID of the principal who last modified the dashboard 
| modifiedDate | long | Timestamp at which the dashboard was last modified 
| qualifier | string | Namespace name 
| usernames | string[] | Users authorized to use the namespace 

###### Example: Namespace Entity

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