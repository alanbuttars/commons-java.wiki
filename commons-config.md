## commons-config.yaml ###
```yaml
poll-every: 60                  # how often to query this file for changes

poll-every-unit: 'seconds'      # time unit corresponding to above property
                                # e.g., 'millseconds', 'seconds', 'minutes', 'hours'

files:                 # list of configuration files to watch
  database:
    file: '/path/to/database.properties'        # Java .properties file
    poll-every: 30
    poll-every-unit: 'seconds'

  users:
    file: '/path/to/users.json'                 # JSON file
    poll-every: 5
    poll-every-unit: 'minutes'

  page-permissions:
    file: '/path/to/page-permissions.xml'       # XML file
    poll-every: 10
    poll-every-unit: 'minutes'

  custom:
    file: '/path/to/custom.csv'                 # custom file
    poll-every: 5
    poll-every-unit: 'minutes'

  client-properties:
    file: '/path/to/client-properties/'         # watch an entire directory
    poll-every: 6
    poll-every-unit: 'hours'
```

## Configuring sources ##
Configuration sources can be registered through the `Watch` class. On application startup, use the `Watch` stubbing methods to (1) register files to be watched, and (2) construct configuration objects:

```java
public class Configurations {

  /* Singleton eventbus to handle all file change events */
  public static final EventBus eventBus;
  
  /* To watch a single .properties file, use ConfigurationPropertiesImpl */
  public static final ConfigurationPropertiesImpl database;

  /* To watch a single .json file, use ConfigurationJsonImpl */
  public static final ConfigurationJsonImpl users;

  /* To watch a single XML file, use ConfigurationXmlImpl */
  public static final ConfigurationXmlImpl pagePermissions;

  /* To watch some custom file, define your own class */
  public static final ConfigurationMyCustomImpl custom;

  /* To watch an entire directory, use ConfigurationDirectoryImpl */
  public static final ConfigurationDirectoryImpl clientProperties;

  static {
    eventBus = new EventBusSyncImpl();
    Watch watch = Watch.commonConfig().withEventBus(eventBus);    

    database = Watch.properties("database").withEventBus(eventBus);
    users = Watch.json("users").withEventBus(eventBus);
    pagePermissions = Watch.xml("page-permissions").withEventBus(eventBus);
    custom = Watch.file("custom").withEventBus(eventBus);
    clientProperties = Watch.directory("client-properties").withEventBus(eventBus);
  }
}
```

### Responding to .properties file changes ###
After registering a .properties file to be watched for changes:

```java
public class Database implements FileEventSubscriber {

  public Database() {
    Configurations.eventBus.register(this);
  }

  public int getNumConnections() {
    return Configurations.database.getInt("num.connections", 100);
  }

  @Override
  public ConfigurationFileImpl subscribeTo() {
    return Configurations.database;
  }
}
```

### Watching a directory ###
Let's say you maintain a directory of configuration files. For example, your application supports client-specific configurations in a directory structure like this:
```
clients/
  hewlett-packard.properties
  ibm.properties
  microsoft.properties
```

```java
public class ClientProperties implements FileEventSubscriber {
  
  private final Map<String, ConfigurationPropertiesImpl> configs;

  public ClientProperties() {
    this.configs = new HashMap<String, ConfigurationPropertiesImpl>();
    Configurations.eventBus.register(this);
  }

  public String getCompanyName(String clientName) {
    return configs.get(clientName).getString("company.name");
  }

  @Override
  public ConfigurationFileImpl subscribeTo() {
    return Configurations.clientProperties;
  }

  @Override
  public void onEvent(FileEvent event) {
    File file = event.getFile();
    String fileName = file.getName(); // e.g., microsoft.properties
    String clientName = fileName.substring(fileName.indexOf("."));

    clientProperties.put(clientName, new ConfigurationPropertiesImpl(file));
  }
}
```