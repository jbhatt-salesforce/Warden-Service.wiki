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
Get Argus alert information on all alerts.     

**Resource URL**   
`/alerts`

**Available Version**  
1.0     

**HTTP Methods**  
GET

**Query Parameters**   

|Name   |Type   |Description   |
|---|---|---|
|alertname   |string   |Alert name   |
|ownername   |string   |Owner of the alert   |   

**Example Response Body**    



    [{
        "id": 100868,
        "createdById": 1,
        "createdDate": 1422483200579,
        "modifiedById": 1,
        "modifiedDate": 1444405128804,
        "name": "P95TRUST Alert",
        "expression": "-24h:myhost.dc0:p95trust:max",
        "cronEntry": "*/15 * * * *",
        "enabled": true,
          
    }]


##Create Policies   
Create Argus alerts.    

**Resource URL**   
`/alerts`

**Available Version**  
1.0     

**HTTP Methods**  
POST

**Request Parameters**   

|Name   |Type   |Description   |
|---|---|---|
|body   |alert   |   |    

##Delete Policies   
Get Argus alerts by specific ID.    

**Resource URL**   
`/alerts/{alertId}`

**Available Version**  
1.0     

**HTTP Methods**  
GET    

**Path Parameter**   

|Name   |Type   |Description   |
|---|---|---|
|alertId   |biginteger   |ID of the alert object   | 


##Update Policies    
Update Argus alerts by specific ID.    

**Resource URL**   
`/alerts/{alertId}`

**Available Version**  
1.0     

**HTTP Methods**  
PUT    

**Path Parameter**   

|Name   |Type   |Description   |
|---|---|---|
|alertId   |biginteger   |ID of the alert object   | 

**Response Body**   
|Name   |Type   |Description   |
|---|---|---|
|body   |alert   |   | 
   

##Get a Policy    
Get Argus alerts by specific ID.    

**Resource URL**   
`/alerts/{alertId}`

**Available Version**  
1.0     

**HTTP Methods**  
GET    

**Path Parameter**   

|Name   |Type   |Description   |
|---|---|---|
|alertId   |biginteger   |ID of the alert object   | 


##Delete a Policy    
Update Argus alerts by specific ID.    

**Resource URL**   
`/alerts/{alertId}`

**Available Version**  
1.0     

**HTTP Methods**  
PUT    

**Path Parameter**   

|Name   |Type   |Description   |
|---|---|---|
|alertId   |biginteger   |ID of the alert object   | 

**Response Body**   
|Name   |Type   |Description   |
|---|---|---|
|body   |alert   |   | 
   

##Update a Policy    
Delete Argus alerts by specific ID. Associated triggers are not deleted from the alert.    

**Resource URL**   
`/alerts/{alertId}`

**Available Version**  
2.0     

**HTTP Methods**  
DELETE    

**Path Parameter**   

|Name   |Type   |Description   |
|---|---|---|
|alertId   |biginteger   |   | 


##Get Levels for Specific Policy    
Get Argus notifications for alerts by specific ID. Associated triggers are not deleted from the alert.    

**Resource URL**   
`/alerts/{alertId}/notifications`

**Available Version**  
1.0     

**HTTP Methods**  
GET    

**Path Parameter**   

|Name   |Type   |Description   |
|---|---|---|
|alertId   |biginteger   |   | 


##Create Levels for Specific Policy    
Create notifications for an alert by the unique ID.     

**Resource URL**   
`/alerts/{alertId}/notifications`

**Available Version**  
1.0     

**HTTP Methods**  
POST    

**Path Parameter**   

|Name   |Type   |Description   |
|---|---|---|
|alertId   |biginteger   |   | 

**Response Body**

|Name   |Type   |Description   |
|---|---|---|
|body   |notification   |   | 


##Delete Levels for Specific Policy    
Delete all notifications for a specific alert Id. Associated triggers are not deleted from the alert. 

**Resource URL**   
`/alerts/{alertId}/notifications`

**Available Version**  
1.0     

**HTTP Methods**  
DELETE    

**Path Parameter**   

|Name   |Type   |Description   |
|---|---|---|
|alertId   |biginteger   |   |


##Update Levels for Specific Policy    
Delete all notifications for a specific alert Id. Associated triggers are not deleted from the alert. 

**Resource URL**   
`/alerts/{alertId}/notifications`

**Available Version**  
1.0     

**HTTP Methods**  
DELETE    

**Path Parameter**   

|Name   |Type   |Description   |
|---|---|---|
|alertId   |biginteger   |   | 


##Get a Suspension Level for a Policy    
Get notifications by unique ID. 

**Resource URL**   
`/alerts/{alertId}/notifications/{notificationId}`

**Available Version**  
1.0     

**HTTP Methods**  
GET    

**Path Parameter**   

|Name   |Type   |Description   |
|---|---|---|
|alertId   |biginteger   |   | 
|notificationId   |biginteger   |   | 


##Delete a Suspension Level for a Policy     
Update a notification having a given notification ID if associated with the given alert ID.  

**Resource URL**     
`/alerts/{alertId}/notifications/{notificationId}`       

**Available Version**      
1.0     

**HTTP Method**   
PUT    

**Path Parameter**    

|Name   |Type   |Description   |
|---|---|---|
|alertId   |biginteger   |   | 
|notificationId   |biginteger   |   |

**Response Body**    

|Name   |Type   |Description   |
|---|---|---|
|body   |notification   |   |     


##Update a Suspension Level for a Policy     
Delete a notification with a specific ID if associated with the given alert ID.  

**Resource URL**     
`/alerts/{alertId}/notifications/{notificationId}`       

**Available Version**      
1.0     

**HTTP Method**   
DELETE    

**Path Parameter**    

|Name   |Type   |Description   |
|---|---|---|
|alertId   |biginteger   |   | 
|notificationId   |biginteger   |   |


##Get Infractions for Specific Policy     
Get all the triggers for the given notification ID.     

**Resource URL**     
`/alerts/{alertId}/notifications/{notificationId}/triggers`       

**Available Version**      
1.0     

**HTTP Method**   
GET    

**Path Parameter**    

|Name   |Type   |Description   |
|---|---|---|
|alertId   |biginteger   |   | 
|notificationId   |biginteger   |   |


##Get an Infraction for Specific Policy     
Get all the triggers for the given notification ID.     

**Resource URL**     
`/alerts/{alertId}/notifications/{notificationId}/triggers`       

**Available Version**      
1.0     

**HTTP Method**   
GET    

**Path Parameter**    

|Name   |Type   |Description   |
|---|---|---|
|alertId   |biginteger   |   | 
|notificationId   |biginteger   |   |


##Get Suspensions for Specific Policy and User    
Disassociate all triggers from the notification having the given notification ID.

**Resource URL**     
`/alerts/{alertId}/notifications/{notificationId}/triggers`       

**Available Version**      
2.0     

**HTTP Method**   
DELETE    

**Path Parameter**    

|Name   |Type   |Description   |
|---|---|---|
|alertId   |biginteger   |   | 
|notificationId   |biginteger   |   |

##Delete Suspensions for Specific Policy and User      
Get a trigger by its ID only if it's associated with the given notification ID. 

**Resource URL**     
`/alerts/{alertId}/notifications/{notificationId}/triggers/{triggerId}`       

**Available Version**      
2.0     

**HTTP Method**   
GET    

**Path Parameter**    

|Name   |Type   |Description   |
|---|---|---|
|alertId   |biginteger   |   | 
|notificationId   |biginteger   |   |    
|triggerId   |biginteger   |   |


##Get Suspensions for Specific Policy   
Disassociate all triggers from the notification having the given notification ID.

**Resource URL**     
`/alerts/{alertId}/notifications/{notificationId}/triggers`       

**Available Version**      
2.0     

**HTTP Method**   
DELETE    

**Path Parameter**    

|Name   |Type   |Description   |
|---|---|---|
|alertId   |biginteger   |   | 
|notificationId   |biginteger   |   |

##Delete Suspensions for Specific Policy      
Get a trigger by its ID only if it's associated with the given notification ID. 

**Resource URL**     
`/alerts/{alertId}/notifications/{notificationId}/triggers/{triggerId}`       

**Available Version**      
2.0     

**HTTP Method**   
GET    

**Path Parameter**    

|Name   |Type   |Description   |
|---|---|---|
|alertId   |biginteger   |   | 
|notificationId   |biginteger   |   |    
|triggerId   |biginteger   |   |   


##Submit Metric for Specific Policy and User   
Disassociate all triggers from the notification having the given notification ID.

**Resource URL**     
`/alerts/{alertId}/notifications/{notificationId}/triggers`       

**Available Version**      
2.0     

**HTTP Method**   
DELETE    

**Path Parameter**    

|Name   |Type   |Description   |
|---|---|---|
|alertId   |biginteger   |   | 
|notificationId   |biginteger   |   |

##Get Metric for Specific Policy and User      
Get a trigger by its ID only if it's associated with the given notification ID. 

**Resource URL**     
`/alerts/{alertId}/notifications/{notificationId}/triggers/{triggerId}`       

**Available Version**      
2.0     

**HTTP Method**   
GET    

**Path Parameter**    

|Name   |Type   |Description   |
|---|---|---|
|alertId   |biginteger   |   | 
|notificationId   |biginteger   |   |    
|triggerId   |biginteger   |   |
