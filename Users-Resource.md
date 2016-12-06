[User Guide](User Guide) | [Web Service API](Web Service API)
***

#Web API user Resources    
Provides methods for users.      

|Endpoint  |Method  |Description  |
|---|---|---|
|[/users](#create-users)  |POST  |Creates a user.  |    
|[/users/id/{userId}](#)  |GET  |Returns the user having the given Id.  |    
|[/users/username/{username}](#username)  |GET  |Returns the user having the given username  |    
|[/users/{userId}/email](#email)  |PUT  |Update user email  |     
|[/users/{userId}/privileged](#permissions)|PUT|Grants or revokes privileged permissions|
|[/users/{userId}/preferences](#preferences)|PUT| User preferences|

##Create Users
Creates a new user.     

**Resource URL**     
`/users`     

**Version Availability**    
2.0     

**Parameters**     

|Name  |Type  |Description  |   
|---|---|---|     
|body   |principaluser   |   |     

##User
Returns the user having the given Id.    

**Resource URL**     
`/users/id/{userId}`     

**Version Availability**    
2.0     

**Parameters**     

|Name  |Type  |Description  |   
|---|---|---|     
|body   |principaluser   |   |

##Username

##Email

##Priveleges

##Preferences
