[User Guide](User Guide) | [Web Service API](Web Service API)
***

#Web API Authentication Endpoints
Provides methods to authenticate users.      

|Endpoint   |Method   |Description   |
|---|---|---|
|[auth/login](###/authlogin)   |POST   |Authenticates user    |  
|[auth/logout](###/auth/logout)    |GET   |Terminates user  |     

##/auth/login    
Authenticates a user session.   

**Available Version**  
2.0

**HTTP Methods**  
POST

**POST Request Parameters**   

|Name   |Type   |Description   |
|---|---|---|
|body   |credentials   |Username and password   |  

**Example Request**    
`{"username":"abc","password":"xyz"}`

***
##/auth/logout
Terminates a user session.   

**Available Version**  
2.0

**HTTP Methods**  
GET

**GET Response**   

|Result Type   |Description   |
|---|---|
|Response code   |200   |  