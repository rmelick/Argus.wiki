### Dashboard

The dashboard object encapsulates information that can be used by a visualization framework to render a dashboard.  The dashboard content is specific to the visualization framework.  Argus web services do not support rendering of metric data or dashboards.

| Name | Type | Description 
| --- | --- | ---
| id | bigint | The unique ID of the dashboard object. 
| createdById | bigint | The unique ID of the principal who created the dashboard. 
| createdDate | long | The epoch timestamp at which the dashboard was created. 
| modifiedById | bigint | The unique ID of the principal who last modified the dashboard. 
| modifiedDate | long | The epoch timestamp at which the dashboard was last modified. 
| name | string | The name of the dashboard. 
| content | string | The content of the dashboard.  The content is specific to the visualization framework being used to render the dashboard. 
| ownerName | string | The name of the principal owner of the dashboard. 
| shared | boolean | Indicates if the dashboard is visible by other users. 
| description | string | A brief description of the dashboard. 

#### Example Dashboard Entity:

```javascript
{
  "id": 100458,
  "createdById": 1,
  "createdDate": 1421868387292,
  "modifiedById": 101402,
  "modifiedDate": 1446760653374,
  "name": "Argus Cluster Metrics",
  "content": "<h1>Hello World!</h1>",
  "ownerName": "admin",
  "shared": false,
  "description": "Shows core metrics for the Argus cluster"
}

```