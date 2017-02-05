[User Guide](User Guide) | [Data Model](Data Model)
***
The Policy object encapsulates information used by warden to suspend users who violate the policy.

| Field Name | Type | Description
| --- | --- | --- 
| id | bigint | ID of the policy object
| id | bigint | ID of the policy object
| id | bigint | ID of the policy object
| id | bigint | ID of the policy object
| id | bigint | ID of the policy object
| createdById | bigint | ID of the principal who created the alert
| createdDate |long | Timestamp at which the alert was created
| modifiedById | bigint | ID of the principal who last modified the alert
| modifiedDate | long | Timestamp at which the alert was last modified
| name | string | Alert name
| expression | string | Metric expression to evaluate trigger conditions
| cronEntry | string | CRON schedule with which to evaluate the alert
| enabled | boolean | Enabled for evaluation
| missingDataNotificationEnabled | boolean | Metric expression notification     
| notificationIds | bigint[] | Notification objects associated with the alert
| triggerIds | bigint[] | Trigger objects associated with the alert
| ownerName | string | Alert owner

###### Example: Alert Entity
```javascript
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
}
```