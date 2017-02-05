[User Guide](User Guide) | [Data Model](Data Model)
***
The Infraction object encapsulates information used by warden to track user’s infraction history.

| Field Name | Type | Description
| --- | --- | --- 
| id | bigint | ID of the infraction object
| createdById | bigint | ID of the principal who created the infraction
| createdDate |long | Timestamp at which the infraction was created
| modifiedById | bigint | ID of the principal who last modified the infraction
| modifiedDate | long | Timestamp at which the infraction was last modified
| policyId | long | The ID of the policy for which this infraction applies
| user | string | The unique user name of the policy
| incurred | long | The time when the infraction occurred
| expires | long | The time when suspension is expired. 0L if not suspended, -1L if suspended indefinitely

###### Example: Alert Entity
```javascript
{
  "id": 100868,
  "createdById": 1,
  "createdDate": 1422483200579,
  "modifiedById": 1,
  "modifiedDate": 1444405128804,
  "user":user1,
  "incurred":100000L,
  "policyId":1,
  "expires":-1L
}
```