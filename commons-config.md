Almost every project requires configurations, and those configurations sometimes require tweaking. Wouldn't it be nice to deploy your application, then adjust configurations and watch them affect the application on the fly? That's what the commons-config module tries to accomplish. Setup is basic:

1. Define a master YAML file which specifies all configuration files used in your application
2. At application startup, build objects referencing those configuration files
3. Use those configuration objects throughout your code

If one of the configuration files specified in your master YAML (or the master YAML itself) is updated, the configuration object associated with it is automatically updated. No redeploy is necessary, so there's no need to worry about application downtime!

## 1. commons-config.yaml ###
The master YAML file is simple. Just define the files to watch and how often to poll them for changes:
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

## 2. Configuring sources ##
Configuration sources can be registered through the `Watch` class. On application startup, use the `Watch` stubbing methods to construct configuration objects using several supported file types (JSON, PROPERTIES, XML, and YAML) or define your own object.

```java
public class Configurations {

  /* Singleton eventbus to handle all file change events */
  public static final EventBus eventBus;
  
  /* To watch a single .properties file, use ConfigurationPropertiesImpl */
  public static final ConfigurationPropertiesImpl database;

  /* To watch a single .json file, use ConfigurationJsonImpl */
  public static final ConfigurationJsonCollectionImpl<List<PagePermission>> pagePermissions;

  /* To watch a single XML file, use ConfigurationXmlImpl */
  public static final ConfigurationXmlImpl<User> adminUser;

  /* To watch some custom file, define your own class */
  public static final ConfigurationMyCustomImpl custom;

  /* To watch an entire directory, use ConfigurationDirectoryImpl */
  public static final ConfigurationDirectoryImpl clientProperties;

  static {
    eventBus = new EventBusSyncImpl();
    Watch watch = Watch.config().withEventBus(eventBus);    

    database = watch.properties("database");
    adminUser = watch.xml("users").mappedTo(User.class);
    pagePermissions = watch.json("page-permissions").mappedTo(new TypeReference<List<PagePermission>>() {});
    custom = watch.file("custom");
    clientProperties = watch.directory("client-properties");
  }
}
```

More file types are defined. Check the side menu.

## 3. Use your configuration objects
Now just use the singleton configuration objects throughout your application:

```java
public List<PagePermission> getPermissionsForUser(User user) {
  String username = Configurations.database.getString("db.username");
  String password = Configurations.database.getString("db.password");
  Connection connection = buildConnection(username, password);
  User adminUser = Configurations.adminUser.getValue();
  List<PagePermission> pagePermissions = Configurations.pagePermissions.getValue();
  if (adminUser.equals(user)) {
    return pagePermission;
  }
  return pagePermissions.filter(p -> !p.requiresAdmin());
}
```