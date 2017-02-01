[User Guide](User Guide) | [Web Service API](Web Service API)
***

#Web API Policy Endpoints
Provides methods to manage policies.     

|Endpoint   |Method   |Description   |
|---|---|---|
|[/policy?username={username}&pid={pid}&service={service}&name={name}](#get-policies)   |GET   |Returns all policies, query parameters are optional   |
|[/policy](#create-policies)   |POST  |Create policies  |   
|[/policy?id={policyId_1}&id={policyId_2}](#delete-policies)   |DELETE  |Delete policies by specifying policy ids |
|[/policy](#update-policies)   |PUT  |Update policies  |
|[/policy/{pid}](#get-a-policy)   |GET  |Returns a policy by specifying its ID   |   
|[/policy/{pid}](#delete-a-policy)   |DELETE  |Deletes a policy and its suspension levels by specifying its ID   |   
|[/policy/{pid}](#update-a-policy)  |PUT  |Updates a policy by specifying its ID   | 
|[/policy/{pid}/level?lid={levelId}](#get-levels-for-specific-policy)   |GET   |Returns all suspension levels for the given policy ID, level id is optional   |
|[/policy/{pid}/level](#create-levels-for-specific-policy)   |POST  |Creates new suspension levels for the given policy ID   |   
|[/policy/{pid}/level?id={levelId}](#delete-levels-for-specific-policy)   |DELETE  |Deletes suspension levels for the given policy ID, level id is optional    |   
|[/policy/{pid}/level](#update-levels-for-specific-policy)   |PUT  |Update all suspension levels for the given policy ID    |   
|[/policy/{pid}/level/{levelId}](#get-a-suspension-level-for-a-policy)   |GET   |Returns a suspension level for a policy by specifying its ID   |
|[/policy/{pid}/level/{levelId}](#delete-a-suspension-level-for-a-policy)   |DELETE   |Deletes a suspension level for a policy by specifying its ID   |
|[/policy/{pid}/level/{levelId}](#update-a-suspension-level-for-a-policy)   |PUT  |Updates a suspension level for a policy by specifying its ID   |  
|[/policy/{pid}/infraction?iid={infractionId}&username={username}](#get-infractions-for-specific-policy)   |GET   |Returns infractions for the given policy ID   |
|[/policy/{pid}/infraction/{iid}](#get-an-infraction-for-specific-policy)   |GET   |Return an infraction for the given policy ID   |
|[/policy/{pid}/user/{username}/suspension?sid={suspensionId}](#get-suspensions-for-specific-policy-and-user)   |GET   |Return suspensions for the given policy ID and username, suspensionId is optional   |
|[/policy/{pid}/user/{username}/suspension?id={suspensionId}](#delete-suspensions-for-specific-policy-and-user)   |DELETE   |Delete suspensions for the given policy ID and username, suspensionId is optional   |
|[/policy/{pid}/suspension](#get-suspensions-for-specific-policy)   |GET   |Return suspensions for the given policy ID   |
|[/policy/{pid}/suspension?id={suspensionId}](#delete-suspensions-for-specific-policy)   |DELETE   |Delete suspensions for the given policy ID, suspensionId is optional   |
|[/policy/{pid}/user/{username}/metric/{value}](#submit-metric-for-specific-policy-and-user)   |POST   |Submits external collected metric data for the given policy ID and username |
|[/policy/{pid}/user/{username}/metric?start={startTime}&end={endTime}](#get-metric-for-specific-policy-and-user)   |GET   |Returns the metric for the given policy ID and username, start time and end time are optional.   |    



##Get Policies    
Returns all policies for the specified query params, which are username, policyId, service, name. All query params are optional. 

**Resource URL**   
`/policy`

**Available Version**  
1.0     

**HTTP Methods**  
GET

**Query Parameters**   

|Name   |Type   |Description   |
|---|---|---|
|username   |string   |User name   |
|policyId   |string   |Policy Id   | 
|service   |string   |Service name   |
|name   |string   |Policy name   |  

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


##Create Policies   
Create WaaS policies.    

**Resource URL**   
`/policy`

**Available Version**  
1.0     

**HTTP Methods**  
POST

**Request Body**   

|Name   |Type   |Description   |
|---|---|---|
|body   |policies   |   |    

**Example Request Body**    

    [{
        "aggregator":"AVG",
        "cronEntry":"0 */4 * * *",
        "defaultValue":0.0,
        "name":"TestName",
        "owners":[  
            "TestOwner"
        ],
        "service":"TestService",
        "subSystem":"TestSubSystem",
        "suspensionLevels":[  
           {  
              "infractionCount":1,
              "levelNumber":1,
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
    }]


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
            "verb":"POST",
            "message":"Successfully created policy.",
            "uiMessage":"Successfully created policy.",
            "devMessage":"Successfully created policy."
         }          
    }]


##Delete Policies   
Delete WaaS policies by specific IDs.    

**Resource URL**   
`/policy/`

**Available Version**  
1.0     

**HTTP Methods**  
DELETE    

**Query Parameters**   

|Name   |Type   |Description   |
|---|---|---|
|policyId   |string   |Policy Id   |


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
            "verb":"DELETE",
            "message":"Successfully deleted policy.",
            "uiMessage":"Successfully deleted policy.",
            "devMessage":"Successfully deleted policy."
         }          
    }]


##Update Policies    
Update WaaS policies by specific IDs.    

**Resource URL**   
`/policy/`

**Available Version**  
1.0     

**HTTP Methods**  
PUT    

**Request Body**   

|Name   |Type   |Description   |
|---|---|---|
|body   |policies   |   |  

**Example Request Body**    

    [{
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
              "id":1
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
    }]    

**Response Body**   

|Name   |Type   |Description   |
|---|---|---|
|body   |policies   |   | 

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
            "verb":"PUT",
            "message":"Successfully updated policy.",
            "uiMessage":"Successfully updated policy.",
            "devMessage":"Successfully udated policy."
         }          
    }]

   
##Get a Policy    
Get a WaaS policy by specific ID.    

**Resource URL**   
`/policy/{policyId}`

**Available Version**  
1.0     

**HTTP Methods**  
GET    

**Path Parameter**   

|Name   |Type   |Description   |
|---|---|---|
|policyId   |string   |policy ID   | 

**Response Body**   

|Name   |Type   |Description   |
|---|---|---|
|body   |policy   |   |

**Example Response Body**    

    {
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
    }

##Delete a Policy    
Delete a WaaS policy by specific ID.    

**Resource URL**   
`/policy/{policyId}`

**Available Version**  
1.0     

**HTTP Methods**  
DELETE    

**Path Parameter**   

|Name   |Type   |Description   |
|---|---|---|
|policyId   |string   |policy ID   | 

**Response Body** 
  
|Name   |Type   |Description   |
|---|---|---|
|body   |policy   |   | 

**Example Response Body**    

    {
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
            "verb":"DELETE",
            "message":"Successfully deleted policy.",
            "uiMessage":"Successfully deleted policy.",
            "devMessage":"Successfully deleted policy."
         }          
    }   

##Update a Policy    
Update a WaaS policy by specific ID. Associated suspension levels are deleted from the policy.    

**Resource URL**   
`/policy/{policyId}`

**Available Version**  
1.0     

**HTTP Methods**  
PUT    

**Path Parameter**   

|Name   |Type   |Description   |
|---|---|---|
|policyId   |string   |   | 

**Request Body**   

|Name   |Type   |Description   |
|---|---|---|
|body   |policy   |   |  

**Example Request Body**    

    {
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
              "id":1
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
    }    

**Response Body**   

|Name   |Type   |Description   |
|---|---|---|
|body   |policy   |   |

**Example Response Body**    

    {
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
            "verb":"PUT",
            "message":"Successfully updated policy.",
            "uiMessage":"Successfully updated policy.",
            "devMessage":"Successfully updated policy."
         }          
    }

##Get Levels for Specific Policy    
Get suspension levels for policy by specific ID.   

**Resource URL**   
`/policy/{pid}/level`

**Available Version**  
1.0     

**HTTP Methods**  
GET    

**Path Parameter**   

|Name   |Type   |Description   |
|---|---|---|
|pid   |string   |policy ID   | 

**Query Parameters**   

|Name   |Type   |Description   |
|---|---|---|
|lid   |string   |Level Id   | 

**Example Response Body**    

    [{
        "entity": {
            "type":"suspensionlevel",            
            "createdById":1,
            "createdDate":1472847819167,         
            "id":1,
            "infractionCount":1,
            "levelNumber":1,
            "modifiedById":10,
            "modifiedDate":1472847819167,
            "policyId":1,
            "suspensionTime":3600000,
        },
        "meta":{  
            "href":"TestHref",
            "status":"200",
            "verb":"GET",
            "message":"This is level 1 out of 3.",
            "uiMessage":"This is level 1 out of 3.",
            "devMessage":"This is level 1 out of 3."
         }          
    }]


##Create Levels for Specific Policy    
Create suspension levels for a policy by specific ID.     

**Resource URL**   
`/policy/{pid}/level`

**Available Version**  
1.0     

**HTTP Methods**  
POST    

**Path Parameter**   

|Name   |Type   |Description   |
|---|---|---|
|pid   |string   |   | 

**Request Body**   

|Name   |Type   |Description   |
|---|---|---|
|body   |levels   |   |  

**Example Request Body**    

    [{   
        "infractionCount":1,
        "levelNumber":1,      
        "policyId":1,
        "suspensionTime":3600000
    }]    


**Response Body**

|Name   |Type   |Description   |
|---|---|---|
|body   |levels   |   | 


    [{
        "entity": {
            "type":"suspensionlevel",            
            "createdById":1,
            "createdDate":1472847819167,         
            "id":1,
            "infractionCount":1,
            "levelNumber":1,
            "modifiedById":10,
            "modifiedDate":1472847819167,
            "policyId":1,
            "suspensionTime":3600000,
        },
        "meta":{  
            "href":"TestHref",
            "status":"200",
            "verb":"POST",
            "message":"Successfully created level.",
            "uiMessage":"Successfully created level.",
            "devMessage":"Successfully created level."
         }          
    }]


##Delete Levels for Specific Policy    
Delete suspension levels for a policy by specifying deleted IDs.

**Resource URL**   
`/policy/{pid}/level`

**Available Version**  
1.0     

**HTTP Methods**  
DELETE    

**Path Parameter**   

|Name   |Type   |Description   |
|---|---|---|
|pid   |string   |   |

**Query Parameters**   

|Name   |Type   |Description   |
|---|---|---|
|lid   |string   |Level Id   | 

**Example Response Body**    

    [{
        "entity": {
            "type":"suspensionlevel",            
            "createdById":1,
            "createdDate":1472847819167,         
            "id":1,
            "infractionCount":1,
            "levelNumber":1,
            "modifiedById":10,
            "modifiedDate":1472847819167,
            "policyId":1,
            "suspensionTime":3600000,
        },
        "meta":{  
            "href":"TestHref",
            "status":"200",
            "verb":"DELETE",
            "message":"Successfully deleted level.",
            "uiMessage":"Successfully deleted level.",
            "devMessage":"Successfully deleted level."
         }          
    }]


##Update Levels for Specific Policy    
Update all suspension levels for a specific policy. 

**Resource URL**   
`/policy/{pid}/level`

**Available Version**  
1.0     

**HTTP Methods**  
PUT    

**Path Parameter**   

|Name   |Type   |Description   |
|---|---|---|
|pid   |string   |   | 

**Request Body**   

|Name   |Type   |Description   |
|---|---|---|
|body   |levels   |   |  

**Example Request Body**    

    [{   
        "id":1,        
        "infractionCount":1,
        "levelNumber":1,      
        "policyId":1,
        "suspensionTime":3600000
    }]    

**Response Body**

|Name   |Type   |Description   |
|---|---|---|
|body   |levels   |   | 


    [{
        "entity": {
            "type":"suspensionlevel",            
            "createdById":1,
            "createdDate":1472847819167,         
            "id":1,
            "infractionCount":2,
            "levelNumber":2,
            "modifiedById":10,
            "modifiedDate":1472847819167,
            "policyId":1,
            "suspensionTime":3600000,
        },
        "meta":{  
            "href":"TestHref",
            "status":"200",
            "verb":"PUT",
            "message":"Successfully updated level.",
            "uiMessage":"Successfully updated level.",
            "devMessage":"Successfully updated level."
         }          
    }]


##Get a Suspension Level for a Policy    
Get a suspension level by unique ID. 

**Resource URL**   
`/policy/{pid}/level/{levelId}`

**Available Version**  
1.0     

**HTTP Methods**  
GET    

**Path Parameter**   

|Name   |Type   |Description   |
|---|---|---|
|pid   |string   |policy ID   | 
|levelId   |string   |level ID   | 

**Response Body**    

|Name   |Type   |Description   |
|---|---|---|
|body   |level   |   | 

    {
        "entity": {
            "type":"suspensionlevel",            
            "createdById":1,
            "createdDate":1472847819167,         
            "id":1,
            "infractionCount":1,
            "levelNumber":1,
            "modifiedById":10,
            "modifiedDate":1472847819167,
            "policyId":1,
            "suspensionTime":3600000,
        },
        "meta":{  
            "href":"TestHref",
            "status":"200",
            "verb":"GET",
            "message":"This is level 1 out of 3.",
            "uiMessage":"This is level 1 out of 3.",
            "devMessage":"This is level 1 out of 3."
         }          
    }

##Delete a Suspension Level for a Policy     
Delete a suspension level for a policy with specific ID.  

**Resource URL**     
`/policy/{pid}/level/{levelId}`       

**Available Version**      
1.0     

**HTTP Method**   
DELETE    

**Path Parameter**    

|Name   |Type   |Description   |
|---|---|---|
|pid   |string   |policy ID   | 
|levelId   |string   |level ID   |

**Response Body**    

|Name   |Type   |Description   |
|---|---|---|
|body   |level   |   |     

    {
        "entity": {
            "type":"suspensionlevel",            
            "createdById":1,
            "createdDate":1472847819167,         
            "id":1,
            "infractionCount":1,
            "levelNumber":1,
            "modifiedById":10,
            "modifiedDate":1472847819167,
            "policyId":1,
            "suspensionTime":3600000,
        },
        "meta":{  
            "href":"TestHref",
            "status":"200",
            "verb":"DELETE",
            "message":"Successfully deleted level.",
            "uiMessage":"Successfully deleted level.",
            "devMessage":"Successfully deleted level."
         }          
    }

##Update a Suspension Level for a Policy     
Update a suspension level for a policy with a specific ID.  

**Resource URL**     
`/policy/{pid}/level/{levelId}`       

**Available Version**      
1.0     

**HTTP Method**   
PUT    

**Path Parameter**    

|Name   |Type   |Description   |
|---|---|---|
|pid   |string   |policy ID   | 
|levelId   |string   |level ID   |

**Request Body**   

|Name   |Type   |Description   |
|---|---|---|
|body   |levels   |   |  

**Example Request Body**    

    [{   
        "id":1,        
        "infractionCount":1,
        "levelNumber":1,      
        "policyId":1,
        "suspensionTime":3600000
    }]

**Response Body**    

|Name   |Type   |Description   |
|---|---|---|
|body   |level   |   | 


    {
        "entity": {
            "type":"suspensionlevel",            
            "createdById":1,
            "createdDate":1472847819167,         
            "id":1,
            "infractionCount":1,
            "levelNumber":1,
            "modifiedById":10,
            "modifiedDate":1472847819167,
            "policyId":1,
            "suspensionTime":3600000,
        },
        "meta":{  
            "href":"TestHref",
            "status":"200",
            "verb":"PUT",
            "message":"Successfully updated level.",
            "uiMessage":"Successfully updated level.",
            "devMessage":"Successfully updated level."
         }          
    }

##Get Infractions for Specific Policy     
Get infractions for the given policy ID.     

**Resource URL**     
`/policy/{pid}/infraction?iid={infractionId}&username={username}`       

**Available Version**      
1.0     

**HTTP Method**   
GET    

**Path Parameter**    

|Name   |Type   |Description   |
|---|---|---|
|pid   |string   |policy ID   | 

**Query Parameters**   

|Name   |Type   |Description   |
|---|---|---|
|iid   |string   |Infraction Id   | 
|username   |string   |username   |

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
         "message":"Incurred by hpotter at 2019-12-20 12:34:08",
         "uiMessage":"Incurred by hpotter at 2019-12-20 12:34:08",
         "devMessage":"Incurred by hpotter at 2019-12-20 12:34:08"
      }         
    }]


##Get an Infraction for Specific Policy     
Get an infraction for the given policy ID.     

**Resource URL**     
`/policy/{pid}/infraction/{iid}`       

**Available Version**      
1.0     

**HTTP Method**   
GET    

**Path Parameter**    

|Name   |Type   |Description   |
|---|---|---|
|pid   |string   |policy ID   | 
|iid   |string   |infraction ID   |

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
         "message":"Incurred by hpotter at 2019-12-20 12:34:08",
         "uiMessage":"Incurred by hpotter at 2019-12-20 12:34:08",
         "devMessage":"Incurred by hpotter at 2019-12-20 12:34:08"
      }         
    }

##Get Suspensions for Specific Policy and User    
Return suspensions for the given policy ID and username.

**Resource URL**     
`/policy/{pid}/user/{username}/suspension`       

**Available Version**      
1.0     

**HTTP Method**   
GET    

**Path Parameter**    

|Name   |Type   |Description   |
|---|---|---|
|pid   |string   |policy ID   | 
|username   |string   |username   |

**Query Parameters**   

|Name   |Type   |Description   |
|---|---|---|
|sid   |string   |suspension ID   | 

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
         "message":"Incurred by hpotter at 2019-12-20 12:34:08",
         "uiMessage":"Incurred by hpotter at 2019-12-20 12:34:08",
         "devMessage":"Incurred by hpotter at 2019-12-20 12:34:08"
      }         
    }]

##Delete Suspensions for Specific Policy and User      
Delete suspensions for the given policy ID and username.

**Resource URL**     
`/policy/{pid}/user/{username}/suspension`       

**Available Version**      
1.0     

**HTTP Method**   
DELETE    

**Path Parameter**    

|Name   |Type   |Description   |
|---|---|---|
|pid   |string   |policy ID   | 
|username   |string   |username   |

**Query Parameters**   

|Name   |Type   |Description   |
|---|---|---|
|id   |string   |suspension ID   | 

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
         "verb":"DELETE",
         "message":"Suspension deleted successfully.",
         "uiMessage":"Suspension deleted successfully.",
         "devMessage":"Suspension deleted successfully."
      }         
    }]

##Get Suspensions for Specific Policy   
Return all suspensions for the given policy ID.

**Resource URL**     
`/policy/{pid}/suspension`       

**Available Version**      
1.0     

**HTTP Method**   
GET    

**Path Parameter**    

|Name   |Type   |Description   |
|---|---|---|
|pid   |string   |policy ID   | 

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
         "message":"Incurred by hpotter at 2019-12-20 12:34:08",
         "uiMessage":"Incurred by hpotter at 2019-12-20 12:34:08",
         "devMessage":"Incurred by hpotter at 2019-12-20 12:34:08"
      }         
    }]

##Delete Suspensions for Specific Policy     
Delete suspensions for the given policy ID.

**Resource URL**     
`/policy/{pid}/suspension`       

**Available Version**      
1.0     

**HTTP Method**   
DELETE    

**Path Parameter**    

|Name   |Type   |Description   |
|---|---|---|
|pid   |string   |policy ID   | 

**Query Parameters**   

|Name   |Type   |Description   |
|---|---|---|
|id   |string   |suspension ID   | 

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
         "verb":"DELETE",
         "message":"Suspension deleted successfully.",
         "uiMessage":"Suspension deleted successfully.",
         "devMessage":"Suspension deleted successfully."
      }         
    }]

##Submit Metric for Specific Policy and User   
Submit metric data with the given policy ID and username.

**Resource URL**     
`/policy/{pid}/user/{username}/metric/{value}`       

**Available Version**      
1.0     

**HTTP Method**   
POST    

**Path Parameter**    

|Name   |Type   |Description   |
|---|---|---|
|pid   |string   |policy ID   | 
|username   |string   |username   |
|value   |string   |metric value   |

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
            "100000":1.0,
            "200000":2.0,
            "300000":3.0,      =======>>>>>>  5 dps returned in default
            "400000":4.0,
            "500000":5.0,
         }
      },
      "meta":{  
         "href":"TestHref",
         "status":"200",
         "verb":"POST",
         "message":"This usage metric data was incurred by you.",
         "uiMessage":"This usage metric data was incurred by you.",
         "devMessage":"This usage metric data was incurred by you."
      }         
    }]

##Get Metric for Specific Policy and User      
Get metric data for the given policy ID and username. 

**Resource URL**     
`/policy /{pid}/user/{username}/metric`       

**Available Version**      
1.0     

**HTTP Method**   
GET    

**Path Parameter**    

|Name   |Type   |Description   |
|---|---|---|
|pid   |string   |policy ID   | 
|username   |string   |username   |  
  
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
