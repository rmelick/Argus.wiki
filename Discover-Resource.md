[User Guide](User Guide) | [Web Service API](Web Service API)
***

#Web API Discover Endpoint
Discover schema records.   

|Endpoint   |Method   |Description   |
|---|---|---|
|[/discover/metrics/schemarecords](#discover-metric-schema-records)   |GET   |Name of the dashboard.   |  
  

##Dsicover Metric Schema Records  

**Resource URL**    
`/discover/metrics/schemarecords`    

**Available Version**  
2.0     

**HTTP Method**      
GET     

**Query Parameters**   

|Name   |Type   |Description   |      
|---|---|---|      
|namespace   |string   |Name of the metric.   |  
|scope     |string   |The scope of the metric.   |  
|metric     |string   |Name of the times series metric.   |  
|tagk     |string   |A map of tag key value pairs for the metric.   |  
|tagv     |string   |A map of tag key value pairs for the metric.   |  
|limit     |int   |   |  
|page     |int   |   |  
|type     |string    |   |  
