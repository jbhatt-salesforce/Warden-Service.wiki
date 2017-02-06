[Examples](Code-Examples)
***

# Warden Filter
This simple example illustrates how to modify/update user access count by using servlet filter. 

# Policy Definitions
To use filter, a policy definition json file is needed
```java
{
  "policies": [
    {
      "url": "url_1",
      "verb": "verb_1",
      "service": "service_1",
      "name": "name_1",
      "owners": ["owner_1.1","owner_1.2"],
      "users": ["user_1.1","user_1.2"],
      "subSystem": "subSystem_1",
      "triggerType": "triggerType_1",
      "aggregator": "aggregator_1",
      "threshold": ["threshold_1.1","threshold_1.2"],
      "timeUnit": "timeUnit_1",
      "defaultValue": "defaultValue_1",
      "cronEntry": "cronEntry_1",
      "levels": [
        {
          "levelNumber": "levelNumber_1.1",
          "infractionCount": "infractionCount_1.1",
          "suspensionTime": "suspensionTime_1.1"
        },
        {
          "levelNumber": "levelNumber_1.2",
          "infractionCount": "infractionCount_1.2",
          "suspensionTime": "suspensionTime_1.2"
        }
        ]
    },
    {
      "url": "url_2",
      "verb": "verb_2",
      "service": "service_2",
      "name": "name_2",
      "owners": ["owner_2.1","owner_2.2"],
      "users": ["user_2.1","user_2.2"],
      "subSystem": "subSystem_2",
      "triggerType": "triggerType_2",
      "aggregator": "aggregator_2",
      "threshold": ["threshold_2.1","threshold_2.2"],
      "timeUnit": "timeUnit_2",
      "defaultValue": "defaultValue_2",
      "cronEntry": "cronEntry_2",
      "levels": [
        {
          "levelNumber": "levelNumber_2.1",
          "infractionCount": "infractionCount_2.1",
          "suspensionTime": "suspensionTime_2.1"
        },
        {
          "levelNumber": "levelNumber_2.2",
          "infractionCount": "infractionCount_2.2",
          "suspensionTime": "suspensionTime_2.2"
        }
        ]
    },
    {
      "url": "url_3",
      "verb": "verb_3",
      "service": "service_3",
      "name": "name_3",
      "owners": ["owner_3.1","owner_3.2"],
      "users": ["user_3.1","user_3.2"],
      "subSystem": "subSystem_3",
      "triggerType": "triggerType_3",
      "aggregator": "aggregator_3",
      "threshold": ["threshold_3.1","threshold_3.2"],
      "timeUnit": "timeUnit_3",
      "defaultValue": "defaultValue_3",
      "cronEntry": "cronEntry_3",
      "levels": [
        {
          "levelNumber": "levelNumber_3.1",
          "infractionCount": "infractionCount_3.1",
          "suspensionTime": "suspensionTime_3.1"
        },
        {
          "levelNumber": "levelNumber_3.2",
          "infractionCount": "infractionCount_3.2",
          "suspensionTime": "suspensionTime_3.2"
        }
        ]
    }
  ]
}
```

# Warden Filter Configuration
In order to use warden filter, warden endpoint, service username, service password and location of policy definition json file need to be configured
```xml
<filter>
   <filter-name>WardenFilter</filter-name>
   <filter-class>WardenFilter</filter-class>
   <init-param>
    <param-name>endpoint</param-name>
    <param-value>https://localhost:8080/wardenws</param-value>
   </init-param>
   <init-param>
    <param-name>username</param-name>
    <param-value>pilotUser</param-value>
   </init-param>
   <init-param>
    <param-name>password</param-name>
    <param-value>pilotPwd</param-value>
   </init-param>
   <init-param>
    <param-name>json_location</param-name>
    <param-value>https://localhost:1314/policyDef_example.json</param-value>
   </init-param>
</filter>
<filter-mapping>
   <filter-name>WardenFilter</filter-name>
   <url-pattern>/*</url-pattern>
</filter-mapping>
```