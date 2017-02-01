[User Guide](User Guide) | [Web Service API](Web Service API)
***

#Web API user Resources    
Provides methods for querying policy and infraction data associated with a specific user.      

|Endpoint  |Method  |Description  |
|---|---|---|
|[/user](#get-all-users)  |GET  |Returns users for which the remote user is authorized to retrieve.  |
|[/{username}](#get-a-user)  |GET  |Returns a user having the given username.  |
|[/user/{username}/policy](#get-policies-for-specific-user)|GET  |Returns policies for the given username.  |
|[/user/{username}/policy/{policyId}/metric?start=-31d&end=-2d](#get-metrics-for-specific-user-and-policy)  |GET  |Returns metrics for the given username and policy ID, start time and end time are optional, the default value for start is -30d, the default value for end is current timestamp  |   
|[/user/{username}/policy/{policyId}/infraction](#get-infractions-for-specific-user-and-policy)  |GET  |Returns infractions for the given username and policy ID.  |
|[/user/{username}/infraction](#get-infractions-for-specific-user)  |GET  |Returns infractions for the given username.  | 
|[/user/{username}/infraction/{infractionId}](#get-an-infraction-for-specific-user)  |GET  |Returns an infraction for the given username.  |    
|[/user/{username}/suspension](#get-suspensions-for-specific-user)  |GET  |Returns infractions for the given username.  |   
|[/user/{username}/suspension/{suspensionId}](#get-a-suspension-for-specific-user)|GET  |Returns an infraction for the given username.  |

##Get All Users
Returns all users.     

**Resource URL**     
`/user`     

**Available Version**    
1.0     

**HTTP Methods**  
GET

**Response Body**   

|Name   |Type   |Description   |
|---|---|---|
|body   |user   |   |

**Example Response Body**    

    [{
        "entity":{  
            "type":"user",
            "id":1,
            "createdById":1,
            "createdDate":1472847819167,
            "modifiedById":10,
            "modifiedDate":1472847819167,
            "username":"exampleuser",
            "email":"user@user.com"
        },
        "meta":{  
            "href":"TestHref",
            "status":"200",
            "verb":"GET",
            "message":"This is your user information.",
            "uiMessage":"This is the information associated with your user.",
            "devMessage":"This data represents your identity.  It is always visible to you and any privileged user."
        }          
    }]

##Get a User
Returns the user with the given username.    

**Resource URL**     
`/user/{username}`     

**Available Version**    
1.0 
    
**HTTP Methods**  
GET 

**Path Parameters**     

|Name  |Type  |Description  |   
|---|---|---|     
|username   |string   |User name   | 

**Response Body**   

|Name   |Type   |Description   |
|---|---|---|
|body   |user   |   |

**Example Response Body**    

    {
        "entity":{  
            "type":"user",
            "id":1,
            "createdById":1,
            "createdDate":1472847819167,
            "modifiedById":10,
            "modifiedDate":1472847819167,
            "username":"exampleuser",
            "email":"user@user.com"
        },
        "meta":{  
            "href":"TestHref",
            "status":"200",
            "verb":"GET",
            "message":"This is your user information.",
            "uiMessage":"This is the information associated with your user.",
            "devMessage":"This data represents your identity.  It is always visible to you and any privileged user."
        }          
    }

##Get Policies for Specific User
Returns all policies for the specific user with the given username.

**Resource URL**   
`/user/{username}/policy`

**Available Version**  
1.0     

**HTTP Methods**  
GET

**Path Parameters**   

|Name   |Type   |Description   |
|---|---|---|
|username   |string   |User name   | 

**Response Body**   

|Name   |Type   |Description   |
|---|---|---|
|body   |policy   |   |

**Example Response Body**    

    [{
        "entity": {
            "type":"policy",
            "aggregator":"AVG",
            "createdById":1,
            "createdDate":1472847819167,
            "cronEntry":"0 */4 * * *",
            "defaultValue":0.0,
            "id":1,
            "modifiedById":10,
            "modifiedDate":1472847819167,
            "name":"TestName",
            "owners":[  
               "TestOwner"
            ],
            "service":"TestService",
            "subSystem":"TestSubSystem",
            "suspensionLevels":[  
               {  
                  "createdById":1,
                  "createdDate":1472847819167,
                  "id":1,
                  "infractionCount":1,
                  "levelNumber":1,
                  "modifiedById":10,
                  "modifiedDate":1472847819167,
                  "policyId":1,
                  "suspensionTime":3600000
               }
            ],
            "thresholds":[  
               0.0
            ],
            "timeUnit":"5min",
            "triggerType":"BETWEEN",
            "users":[  
               "TestUser"
            ] 
        },
        "meta":{  
            "href":"TestHref",
            "status":"200",
            "verb":"GET",
            "message":"You are subject to this policy.",
            "uiMessage":"You are subject to this policy.",
            "devMessage":"You are subject to this policy."
         }          
    }]

##Get Metrics for Specific User and Policy      
Get metric data for the given username and policy ID. 

**Resource URL**     
`/user/{username}/policy/{policyId}/metric`   

**Available Version**      
1.0     

**HTTP Method**   
GET    

**Path Parameter**    

|Name   |Type   |Description   |
|---|---|---| 
|username   |string   |username   | 
|policyId   |string   |policy ID   | 
  
**Query Parameter**    

|Name   |Type   |Description   |
|---|---|---|
|start   |string   |start timestamp   | 
|end   |string   |end timestamp   | 

**Example Response Body**    

    [{
        "entity":{  
         "type":"metric",     
         "id":1,
         "createdById":1,
         "createdDate":1472847819167,
         "modifiedById":10,
         "modifiedDate":1472847819167,
         "policyId":1,
         "username":"hpotter",
         "datapoints":{
            "100000":1.0
         }
      },
      "meta":{  
         "href":"TestHref",
         "status":"200",
         "verb":"GET",
         "message":"This usage metric data was incurred by you.",
         "uiMessage":"This usage metric data was incurred by you.",
         "devMessage":"This usage metric data was incurred by you."
      }         
    }]

##Get Infractions for Specific User and Policy   
Get infractions for the given username and policy ID.     

**Resource URL**     
`/user/{username}/policy/{policyId}/infraction`       

**Available Version**      
1.0     

**HTTP Method**   
GET    

**Path Parameter**    

|Name   |Type   |Description   |
|---|---|---|
|username   |string   |User name   | 
|policyId   |string   |Policy ID   |

**Example Response Body**    

    [{
        "entity":{  
         "type":"infraction",
         "id":1,
         "createdById":1,
         "createdDate":1472847819167,
         "modifiedById":10,
         "modifiedDate":1472847819167,
         "value":10.0,
         "policyId":1,
         "userId":1,
         "username":"hpotter",
         "infractionTimestamp":100000,
         "expirationTimestamp":-1
      },
      "meta":{  
         "href":"TestHref",
         "status":"200",
         "verb":"GET",
         "message":"This infraction was incurred by the specified user.",
         "uiMessage":"This infraction was incurred by the specified user.",
         "devMessage":"This infraction was incurred by the specified user."
      }         
    }]

##Get Infractions for Specific User
Get infractions for the given username.     

**Resource URL**     
`/user/{username}/infraction`       

**Available Version**      
1.0     

**HTTP Method**   
GET    

**Path Parameter**    

|Name   |Type   |Description   |
|---|---|---|
|username   |string   |User name   | 

**Example Response Body**    

    [{
        "entity":{  
         "type":"infraction",
         "id":1,
         "createdById":1,
         "createdDate":1472847819167,
         "modifiedById":10,
         "modifiedDate":1472847819167,
         "value":10.0,
         "policyId":1,
         "userId":1,
         "username":"hpotter",
         "infractionTimestamp":100000,
         "expirationTimestamp":-1
      },
      "meta":{  
         "href":"TestHref",
         "status":"200",
         "verb":"GET",
         "message":"This infraction was incurred by the specified user.",
         "uiMessage":"This infraction was incurred by the specified user.",
         "devMessage":"This infraction was incurred by the specified user."
      }         
    }]

##Get an Infraction for Specific User     
Get an infraction for the given username.     

**Resource URL**     
`/user/{username}/infraction/{infractionId}`       

**Available Version**      
1.0     

**HTTP Method**   
GET    

**Path Parameter**    

|Name   |Type   |Description   |
|---|---|---|
|username  |string   |User name   | 
|infractionId   |string   |infraction ID   |

**Example Response Body**    

    {
        "entity":{  
         "type":"infraction",
         "id":1,
         "createdById":1,
         "createdDate":1472847819167,
         "modifiedById":10,
         "modifiedDate":1472847819167,
         "value":10.0,
         "policyId":1,
         "userId":1,
         "username":"hpotter",
         "infractionTimestamp":100000,
         "expirationTimestamp":-1
      },
      "meta":{  
         "href":"TestHref",
         "status":"200",
         "verb":"GET",
         "message":"This infraction was incurred by the specified user.",
         "uiMessage":"This infraction was incurred by the specified user.",
         "devMessage":"This infraction was incurred by the specified user."
      }         
    }

##Get Suspensions for Specific User   
Return suspensions for the given username.

**Resource URL**     
`/user/{username}/suspension`       

**Available Version**      
1.0     

**HTTP Method**   
GET    

**Path Parameter**    

|Name   |Type   |Description   |
|---|---|---| 
|username   |string   |User name   |

**Example Response Body**    

    [{
        "entity":{  
         "type":"infraction",     =======>>>>>>  suspension is special type of infraction, don't feel confused
         "id":1,
         "createdById":1,
         "createdDate":1472847819167,
         "modifiedById":10,
         "modifiedDate":1472847819167,
         "value":10.0,
         "policyId":1,
         "userId":1,
         "username":"hpotter",
         "infractionTimestamp":100000,
         "expirationTimestamp":-1
      },
      "meta":{  
         "href":"TestHref",
         "status":"200",
         "verb":"GET",
         "message":"This suspension was incurred by the specified user.",
         "uiMessage":"This suspension was incurred by the specified user.",
         "devMessage":"This suspension was incurred by the specified user."
      }         
    }]

##Get a Suspension for Specific User
Return suspensions for the given username.

**Resource URL**     
`/user/{username}/suspension/{suspensionId}`       

**Available Version**      
1.0     

**HTTP Method**   
GET    

**Path Parameter**    

|Name   |Type   |Description   |
|---|---|---| 
|username   |string   |User name   |
|suspensionId   |string   |Suspension ID   |

**Example Response Body**    

    {
        "entity":{  
         "type":"infraction",     =======>>>>>>  suspension is special type of infraction, don't feel confused
         "id":1,
         "createdById":1,
         "createdDate":1472847819167,
         "modifiedById":10,
         "modifiedDate":1472847819167,
         "value":10.0,
         "policyId":1,
         "userId":1,
         "username":"hpotter",
         "infractionTimestamp":100000,
         "expirationTimestamp":-1
      },
      "meta":{  
         "href":"TestHref",
         "status":"200",
         "verb":"GET",
         "message":"This suspension was incurred by the specified user.",
         "uiMessage":"This suspension was incurred by the specified user.",
         "devMessage":"This suspension was incurred by the specified user."
      }         
    }

