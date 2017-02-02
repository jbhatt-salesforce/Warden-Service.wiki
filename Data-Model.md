[User Guide](User Guide)
***

# WaaS Data Model Reference

|Object|Description|
|------|-----------|
|[Policy](Policy)|Policy information that can be used by warden to suspend users who violate the policy. | 
|[SuspensionLevel](SuspensionLevel)|SuspensionLevel information defined by customer. Warden use suspension level to determine how long to suspend a user based on user’s infraction count. SuspensionLevel must be associated with an existing policy |
|[Infraction](Infraction)|Infraction information that can be used by warden to track user’s infraction history. |
|[Credentials](Credentials)|Principal login information used to authenticate. |
|[Metric](Metric)|Information about time-series values. |
|[User](User)|Information about a principal user. |
