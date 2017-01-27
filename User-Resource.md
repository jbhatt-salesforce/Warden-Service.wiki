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
Creates a new user.     

**Resource URL**     
`/users`     

**Version Availability**    
2.0     

**Parameters**     

|Name  |Type  |Description  |   
|---|---|---|     
|body   |principaluser   |   |     

##Get a User
Returns the user having the given Id.    

**Resource URL**     
`/users/id/{userId}`     

**Version Availability**    
2.0     

**Parameters**     

|Name  |Type  |Description  |   
|---|---|---|     
|body   |principaluser   |   |

##Get Policies for Specific User

##Get Metrics for Specific User and Policy

##Get Infractions for Specific User and Policy

##Get Infractions for Specific User

##Get an Infraction for Specific User

##Get Suspensions for Specific User

##Get a Suspension for Specific User
