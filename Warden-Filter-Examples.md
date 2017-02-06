[Examples](Code-Examples)
***

# Warden SDK  
This simple example illustrates how to modify/update user access count. 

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