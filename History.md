### History

The History object encapsulates runtime information for data model objects that can be evaluated in some way.  For example, an alert.

| Name | Type | Description 
| --- | --- | ---
| id | bigint | The unique ID of the history object. 
| createdDate | long | The epoch timestamp at which the history was created. 
| message | string | The informational message associated with the history object. 
| entityId | bigint | The unique ID of the data object with which the history entry is associated. 
| jobStatus | string | The status of the object evaluation. 
| waitTime | long | The time in milliseconds the object was waiting to be evaluated. 
| executionTime | long | The time in milliseconds taken to evaluate the object. 

#### Example History Entity:

```javascript
{
  "id": 47292399,
  "createdDate": 1447022110758,
  "message": "11/08/2015 22:35:10 GMT : Job started.",
  "entityId": 100332,
  "jobStatus": "SUCCESS",
  "waitTime": 0,
  "executionTime": 71
}
```