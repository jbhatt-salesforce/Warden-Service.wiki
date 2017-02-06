[User Guide](User Guide)
***

#About the WaaS(Warden As a Service) Web Service API    
Our WaaS web service API provides users with fast and reliable access to manage warden policies and query users' usage and infractions. You can also use the WaaS Web Service API to retrieve and manage WaaS suspension data. 

###Requests    
Based on simple REST principles, our web service API endpoints return metadata in JSON format.    

List of available endpoints: `http://<base_url>/help` 

Detailed endpoint help: `http://<base_url>/<endpoint>/help`      



|Verb   |Description   |
|---|---|
|GET   |Used for retrieving resources   |
|POST   |Used for creating resources   |  
|PUT   |Used for changing and replacing resources   |
|DELETE   |Used for deleting resources   |      

###Responses   
All data is received as a JSON object. The Web API [Data Model](Data Model) provides a description of all retrievable objects. 



##Web Service API Reference    

| Resource  | Description  | Supported HTTPS Method  | Endpoint  |
|---|---|---|---|
|[Authentication](Authentication Resource)   |Provides methods to authenticate users   |POST, GET   |/auth   |
|[Management](Management Resource)   |Provides methods to manage the services   |PUT   |/management   |
|[Policy](Policy Resource)   |Provides methods to manage policies   |PUT, POST, GET, DELETE   |/policy   |
|[User](User Resource)   |Provides methods to query users' usage and infractions   |GET   |/user   |



