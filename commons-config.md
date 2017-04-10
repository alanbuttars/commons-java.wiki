## commons-config.yaml ###
```yaml
master:
  poll-every: 60                  # how often to query this file for changes

  poll-every-unit: 'seconds'      # time unit corresponding to above property
                                  # e.g., 'millseconds', 'seconds', 'minutes', 'hours'

  pool-size: 10                   # number of threads in the pool of file polls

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
  public static final ConfigurationJsonCollectionImpl<List<User>> users;

  /* To watch a single XML file, use ConfigurationXmlImpl */
  public static final ConfigurationXmlImpl<PagePermissions> pagePermissions;

  /* To watch some custom file, define your own class */
  public static final ConfigurationMyCustomImpl custom;

  /* To watch an entire directory, use ConfigurationDirectoryImpl */
  public static final ConfigurationDirectoryImpl clientProperties;

  static {
    eventBus = new EventBusSyncImpl();
    Watch watch = Watch.config().withEventBus(eventBus);    

    database = watch.properties("database");
    users = watch.json("users").mappedTo(new TypeReference<List<User>>() {});
    pagePermissions = watch.xml("page-permissions").mappedTo(PagePermission.class);
    custom = watch.file("custom");
    clientProperties = watch.directory("client-properties");
  }
}
```