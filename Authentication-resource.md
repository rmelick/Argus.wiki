[User Guide](User Guide) | [Web Service API](Web Service API)
***

#Web API Authentication Endpoints
Provides methods to authenticate users.      

|Endpoint   |Method   |Description   |
|---|---|---|
|[auth/login](###/authlogin)   |POST   |Authenticates a user session.   |  
|[auth/logout](###/auth/logout)    |GET   |Terminates a user session.   |     

##/auth/login    
Authenticates a user session.   

**Available Version**  
2.0

**HTTP Methods**  
POST

**POST Request Parameters**   

|Name   |Type   |Description   |
|---|---|---|
|body   |credentials   |The username and password.   |  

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