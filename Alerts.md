[User Guide](User Guide)
***

#Working with Suspensions
Suspension is a special type of infraction with expiration time value. Warden will only provide notification in the form of events for when a policy is violated. It is up to the calling code to take action upon receiving these events. The real user suspension action is performed by the service who calls warden. Similarly, the real user reinstatement action is also done by the service if indefinite suspension happens. Re-instatement of indefinitely suspended users must be accomplished by having an administrator call the reinstatement method on Warden. It cannot be accomplished via the Warden client.     

The protected service specifies the suspension level, infraction count and suspension level associated with their policies.  If the infraction count is hit by some user, warden service will use this information to update users dossier.  

If a user is suspended, once the user tries to access the service again, the service will receive a error response containing all the information about this suspension and associated policy.

Suspension records that do not have an expiration are considered indefinite suspensions.  These suspensions may only be cleared explicitly by invoking the clear reinstate user method on the warden service.  When an indefinite suspension is cleared, the re-instatement time will be set to the current time and the infraction will remain as part of the history until that time it is no longer needed for policy evaluation.

##Infraction Structure       
An infraction includes policy id, user, incurred time, and expires time.

|Component|Description|
|---------|-----------| 
|policyId|The ID of the policy for which this history applies|
|user|The unique user name of the policy|
|incurred|The time when the infraction occurred|
|expires|The time when suspension is expired. 0L if not suspended, -1L if suspended indefinitely|

##Manage Suspensions/Infractions
The process of managing suspension/infraction data to Warden can be done by calling [Infraction REST API](Infraction). A request is issued to the /warden/infraction web service endpoint.  

