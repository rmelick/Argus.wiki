[User Guide](User Guide) | [Web Service API](Web Service API)
***

#Web API Audit Endpoints    
Provides methods to retrieve the audit trail history for an Argus object. Audit trails provide a history of changes and other events for an object. 

|Endpoint   |Method   |Description   |
|---|---|---|
|[/audit/{id}](#/audit/{id})       |GET   |Returns the audit trail for a given ID.   |    
|[/audit/entity/{entityid}](#/audit/entity/{entityid})    |GET   |Returns the audit trails for an entity.    |
 
##/audit/{id}
**Description**    
Returns the audit trail for a given Id.      

**Available Version**  
2.0      

**HTTP Methods**  
GET      

**Get Response Parameters**   

|Name   |Type   |Description   |
|---|---|---|
|id   |biginteger   |The ID name of the audit trail.   |


**Example Response Body**    



    [{
        "id": 47288762,
        "createdDate": 1447017621561,
        "message": "Updated Dashboard",
        "entityId":"298121"  
    }]

***   
##/audit/entity/{entityid}    

**Description**
Returns the audit trails for an entity.    
 
**Available Version**    
2.0    

**HTTP Methods**   
GET    

**Get Response Parameter**   
 
|Name   |Type   |Description   |
|---|---|---|
|entityid   |biginteger   |The entity for which to retrieve the audit trail.   |
|limit   |biginteger   |The maximum number of records to return.   |     