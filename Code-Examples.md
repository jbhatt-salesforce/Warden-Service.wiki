[Examples](Code-Examples)
***

# Warden SDK  
This simple example illustrates how to modify/update user access count. 

```Java
int maxConnections = 100;
try (
    WardenService service = WardenService.getInstance(
      "https://warden.mycompany.com/warden-ws",
      maxConnections);
) {
    DefaultWardenClient client = new DefaultWardenClient(wardenService, "aUsername", "aPassword");
    Policy result = new Policy();

    policy.setService("TestService");
    policy.setName("TestName");
    policy.setOwners(Arrays.asList("TestOwner"));
    policy.setUsers(Arrays.asList("TestUser"));
    policy.setSubSystem("TestSubSystem");
    policy.setTriggerType(Policy.TriggerType.BETWEEN);
    policy.setAggregator(Policy.Aggregator.AVG);
    policy.setThresholds(Arrays.asList(0.0));
    policy.setTimeUnit("5min");
    policy.setDefaultValue(0.0);
    policy.setCronEntry("0 */4 * * *");
    

    client.register(Arrays.asList(new Policy[] { policy }));
    client.updateMetric(policy, "TestUser", 1.0);
    Thread.currentThread().sleep(45000);
    client.unregister();
}

# Warden Filter  
This simple example illustrates how to modify/update user access count using warden filter. 

```Java
int maxConnections = 100;
try (
    WardenService service = WardenService.getInstance(
      "https://warden.mycompany.com/warden-ws",
      maxConnections);
) {
    DefaultWardenClient client = new DefaultWardenClient(wardenService, "aUsername", "aPassword");
    Policy result = new Policy();

    policy.setService("TestService");
    policy.setName("TestName");
    policy.setOwners(Arrays.asList("TestOwner"));
    policy.setUsers(Arrays.asList("TestUser"));
    policy.setSubSystem("TestSubSystem");
    policy.setTriggerType(Policy.TriggerType.BETWEEN);
    policy.setAggregator(Policy.Aggregator.AVG);
    policy.setThresholds(Arrays.asList(0.0));
    policy.setTimeUnit("5min");
    policy.setDefaultValue(0.0);
    policy.setCronEntry("0 */4 * * *");
    

    client.register(Arrays.asList(new Policy[] { policy }));
    client.updateMetric(policy, "TestUser", 1.0);
    Thread.currentThread().sleep(45000);
    client.unregister();
}