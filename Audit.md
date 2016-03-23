### Audit

The Audit object encapsulates change information for data model objects.

| Name | Type | Description
| --- | --- | ---
| id | bigint | The unique ID of the audit object.
| createdDate | long | The epoch timestamp at which the alert was created.
| message | string | The informational message assocuated with the audit object.
| entityId | bigint | The unique ID of the data object with which the audit entry is associated.

#### Audit Entity Example:

```javascript
{
  "id": 47288762,
  "createdDate": 1447017621561,
  "message": "Updated dashboard",
  "entityId": 298121
}
```