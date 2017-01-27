[User Guide](User Guide) | [Web Service API](Web Service API)
***

#Web API Management Endpoints     
Provides methods to retrieve the audit trail history for an Argus object. Audit trails provide a history of changes and other events for an object.     

|Endpoint   |Method   |Description   |
|---|---|---|
|[/management/privilege](#administrative-privileges)   |PUT   |Grants administrative privileges   |



##Administrative Privileges

**Resource URL**     
`/management/administratorprivilege`

**Available Version**     
1.0      

**HTTP Method**      
PUT      

**Form Parameters**

|Name     |Type    |Description    |
|---|---|---|
|username    |string     |Name of the user whom the administrator privileges will be updated     |
|privileged    |string    |True if the user has administrator privileges     |       