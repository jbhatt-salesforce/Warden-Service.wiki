[User Guide](User Guide) | [Data Model](Data Model)
***
The Policy object encapsulates information used by warden to suspend users who violate the policy.

| Field Name | Type | Description
| --- | --- | --- 
| id | bigint | ID of the policy object
| createdById | bigint | ID of the principal who created the policy
| createdDate |long | Timestamp at which the policy was created
| modifiedById | bigint | ID of the principal who last modified the policy
| modifiedDate | long | Timestamp at which the policy was last modified
| service | string | The service associated with this policy
| name | string | The name of the policy
| owner | string[] | The unique names of the owners who own the policy
| user | string[] | The unique names of the users warden executes warden events to 
| subsystem | string | The sub-system to which the policy applies
| metricName | string | The metric name corresponding to this policy. User have to make sure the metrics already exist. This is a read-only field whose value is calculated from the policy information and the affected user. The metric name will be generated from the policy’s service and name fields along with the supplied user.
| triggerType | TriggerType | The trigger type that is associated for this policy
| aggregator | string | The aggregator used to aggregate data points across different time series for this policy’s usage metrics
| threshold | double[] | The threshold value(s) for this policy
| timeUnit | string | Indicates the timeunit for usage metric
| defaultValue | double | The default value for the metric
| cronEntry | string | CRON schedule with which to evaluate the policy

###### Example: Policy Entity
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