[User Guide](User Guide) | [Web Service API](Web Service API)
***

#Web API Authentication Endpoints
Provides methods to authenticate users.      

|Endpoint   |Method   |Description   |
|---|---|---|
|[auth/login](#login)   |POST   |Authenticates user    |  
|[auth/logout](#logout)    |GET   |Terminates user  |     

##Login    
Authenticates a user session.   

**Resource URL**   
`/auth/login`

**Available Version**  
1.0

**HTTP Methods**  
POST

**POST Request Parameters**   

|Name   |Type   |Description   |
|---|---|---|
|body   |credentials   |Username and password   |  

**Example Request**    
`{"username":"abc","password":"xyz"}`


##Logout
Terminates a user session.   

**Resource URL**   
`/auth/logout`

**Available Version**  
1.0

**HTTP Methods**  
GET

**GET Response**   

|Result Type   |Description   |
|---|---|
|Response code   |200   |  