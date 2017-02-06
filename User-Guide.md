[Getting Started](getting Started)
***
##Register
Register customer service when start up warden service. Because the service and subsystem could be running on multiple hosts, customer should register callback port and let warden know the host and IP address as well. If user registers with warden for the first time, warden will create all the policies maintained on customer side. Otherwise, Warden will read policies and infraction history, then populate the internal cache data for user to retrieve. 

##Unregister
Unregister customer service when shut down warden service.

##UpdateMetric
Update a customer service’s usage metric if user is not suspended. Otherwise, will return a Response with SuspensionException which encapsulates all the suspension information, such as infraction timestamp and reinstatement timestamp, etc. Policy , user and  new value are required. 

##ModifyMetric
Modify a customer service’s usage metric if user is not suspended. Otherwise, will return a Response with SuspensionException which encapsulates all the suspension information, such as infraction timestamp and reinstatement timestamp, etc. Policy , user and  delta value are required. 
