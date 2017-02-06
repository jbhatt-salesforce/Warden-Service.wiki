[User Guide](User Guide)
***

#Working with Policies
Policy is an entity which encapsulates information used by Warden to perform enforcement. Policies are managed by the calling code, and Warden provides method to manage them. Warden also exposes methods by which a service can update usage statistics for the service to be used to evaluate suspensions.  Once a policy is created on warden, one alert or a set of alerts will be created based on the users to which the policy applies. The evaluation cadence is defined by the policy owner as part of the policy.       

##Policy Structure       
A policy includes service, name, owners, users, subsystem, triggerType, aggregator, threshold, timeUnit,defaultValue and cronEntry.

|Component|Description|
|---------|-----------| 
|service|The service associated with this policy|
|name|The name of the policy|
|owners|The unique names of the owners who own the policy|
|users|The unique names of the users warden executes warden events to|
|subsystem|The sub-system to which the policy applies|
|triggerType|The trigger type that is associated for this policy|
|aggregator|The aggregator used to aggregate data points across different time series for this policy's usage metrics|
|threshold|The threshold value(s) for this policy|
|timeUnit|Indicates the timeunit for usage metric|
|defaultValue|The default value for the metric|
|cronEntry|The schedule for evaluation|

##Manage Policies
The process of writing policy data to Warden can be done by calling [Policy REST API](Policy). A POST request is issued to the /warden/policy web service endpoint with a JSON payload describing the policy data to be written.

Policy data created by Warden Client first and then pushed to Warden Core. For every register call, Warden Client reconcile polices with Warden Core first, so customers need to maintain all their policy definitions when they interact with Warden Client.  

The Warden scheduler uses CRON Entry to schedule the alert for unexpected user usage data. The CRON Entry represents the time and frequency of alert evaluation.      

Warden will auto-generate Metric Expression, trigger and alert based on customers' policy definition to evaluate and monitor user usage data.     

