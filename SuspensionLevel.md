[User Guide](User Guide) | [Data Model](Data Model)
***
The SuspensionLevel object encapsulates information defined by customer. Warden use suspension level to determine how long to suspend a user based on user’s infraction count. SuspensionLevel must be associated with an existing policy.

| Field Name | Type | Description
| --- | --- | --- 
| id | bigint | ID of the suspension level object
| createdById | bigint | ID of the principal who created the suspension level
| createdDate |long | Timestamp at which the suspension level was created
| modifiedById | bigint | ID of the principal who last modified the suspension level
| modifiedDate | long | Timestamp at which the suspension level was last modified
| policyId | long | The ID of the policy for which this suspension level applies
| levelNumber | int | The level number customer defines
| infractionCount | int | The number of infractions customer defines to suspend a user
| suspensionTime | long | The period customer defines to suspend a user

###### Example: Alert Entity
```javascript
{
  "id": 100868,
  "createdById": 1,
  "createdDate": 1422483200579,
  "modifiedById": 1,
  "modifiedDate": 1444405128804,
  "infractionCount":1,
  "levelNumber":1,
  "policyId":1,
  "suspensionTime":3600000
}
```