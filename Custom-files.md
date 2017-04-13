If you would like to configure your application with a custom file type, you can do so easily.

### 1. Write your custom configuration file(s)
```
# clients.csv
id,company,parent
1,Apple,
2,Google,Alphabet
3,Venmo,PayPal
4,Braintree,PayPal
```

### 2. Reference the custom file in your master YAML
Select how often you want the files to be polled.
```yaml
# commons.config.yml
master:
  poll-every: 60
  poll-every-unit: 'seconds'
  pool-size: 10

files:
  clients:
    file: '/path/to/clients.csv'
    poll-every: 1
    poll-every-unit: 'hour'
```

### 3. Define your own configuration object
Simply extend the `ConfigurationAbstractImpl` class and define how your configuration value will be loaded.

```java
public class ConfigurationClientsImpl extends ConfigurationAbstractImpl<List<Client>> {
  
  public ConfigurationClientsImpl(String sourceId, File configFile, EventBus eventBus) throws IOException {
    super(sourceId, eventBus);
    init(configFile);
  }

  @Override
  public List<Client> load(File configFile) throws IOException {
    List<Client> clients = new ArrayList<>();
    try (Scanner scanner = new Scanner(configFile)) {
      while (scanner.hasNextLine()) {
        String line = scanner.nextLine();
        String[] lineParts = line.split(",");
        Client client = new Client(lineParts[0], lineParts[1], lineParts[2]);
        clients.add(client);
      }
    }
    return clients;
  }
}
```

### 4. On application startup, create your configuration objects
```java
public class Configurations {

  public static final ConfigurationClientsImpl clients;

  static {
    EventBus eventBus = new EventBusSyncImpl();
    Watch watch = Watch.config("/path/to/commons.config.yml").withEventBus(eventBus);    

    clients = watch.custom("clients").mappedWith(new Function<CustomConfigurationParams, ConfigurationClientsImpl>() {
      @Override
      public ConfigurationClientsImpl apply(CustomConfigurationParams params) {
        try {
          return new ConfigurationClientsImpl(params.getSourceId(), params.getFile(), params.getEventBus());
        }
        catch (IOException e) {
          throw new RuntimeException(e);
        }
      }
    });
  }
}
```

### 4. Use your configuration objects throughout your code
The files will be polled as often as configured in the master YAML. When your custom file is updated, the following poll will update the list of clients. Configure your application on the fly!

```java
public static void main(String[] args) {
  String company1 = Configurations.clients.getValue().get(0).getCompany();
  String company2 = Configurations.clients.getValue().get(1).getCompany();
}
```