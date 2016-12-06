[User Guide](User Guide) | [Data Model](Data Model)
***

An audit object encapsulates change information for data model objects.

| Field Name | Type | Description
| --- | --- | ---
| id | bigint | ID of the audit object
| createdDate | long | Timestamp at which the alert was created
| message | string | Message associated with the audit object
| entityId | bigint | ID of the data object with which the audit entry is associated

###### Example: Audit Entity

```javascript
{
  "id": 47288762,
  "createdDate": 1447017621561,
  "message": "Updated dashboard",
  "entityId": 298121
}
```