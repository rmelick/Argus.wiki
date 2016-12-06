[User Guide](User Guide) | [Web Service API](Web Service API)
***

#Web API Batches Endpoints
Provides methods to manage batches.      

|Endpoint   |Method   |Description   |
|---|---|---|
|[/batches](#get-user-batches)   |GET   |Returns all batches |  
|[/batches/{batchId}](#get-batch)   |GET   |Returns batch by UUID   |  
|[/batches/{batchId}](#delete-batch)    |DELETE   |Delete batch by UUID   |      

##Get User Batches    
Returns all batches owned by the current user and their statuses.    

**Resource URL**     
`/batches`      

**Available Version**   
2.0     

**HTTP Method**    
GET     

##Get Batch   
Returns a batch by its UUID. Includes query results if they have been computed.   

**Resource URL**     
`/batches/{batchId}`      

**Available Version**   
2.0     

**HTTP Method**    
GET     

**Query Parameters**     

|Name   |Type   |Description   |
|---|---|---|
|batchId   |string   |UUID of batch   |  

##Delete Batch 
Deletes the batch with the given UUID.  

**Resource URL**     
`/batches/{batchId}`      

**Available Version**   
2.0     

**HTTP Method**    
DELETE     

**Query Parameters**     

|Name   |Type   |Description   |
|---|---|---|
|batchId   |string   |UUID of batch   | 