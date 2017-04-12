Almost every project requires configurations, and those configurations sometimes require tweaking. Wouldn't it be nice to deploy your application, then adjust configurations and watch them affect the application on the fly? That's what the commons-config module tries to accomplish. Setup is basic:

1. Define a master YAML file which specifies all configuration files used in your application
2. At application startup, build objects referencing those configuration files
3. Use those configuration objects throughout your code

If one of the configuration files specified in your master YAML (or the master YAML itself) is updated, the configuration object associated with it is automatically updated. No redeploy is necessary, so there's no need to worry about application downtime!

## 1. Define a commons.config.yml ###
The master YAML file is simple. Just define the files to watch and how often to poll them for changes:
```yaml
master:                           # referring to this file itself
  poll-every: 60                  # how often to query this file for changes

  poll-every-unit: 'seconds'      # time unit corresponding to above property
                                  # e.g., 'millseconds', 'seconds', 'minutes', 'hours'

  pool-size: 10                   # number of threads in the pool of file polls

files:                                   # list the configuration files to watch
  database:                              # give each file an alias
    file: '/path/to/database.properties'
    poll-every: 30
    poll-every-unit: 'seconds'

  users:
    file: '/path/to/users.json'
    poll-every: 5
    poll-every-unit: 'minutes'

  page-permissions:
    file: '/path/to/page-permissions.xml'
    poll-every: 10
    poll-every-unit: 'minutes'

  client-properties:
    file: '/path/to/clients/'
    poll-every: 6
    poll-every-unit: 'hours'
```

## 2. Create a `Watch` instance
On application startup, create a singleton instance of the `Watch` class. You can create this instance in one of two ways:

### A. Set the YAML path in a system property
In your code:
```java
public static void main(String[] args) {
  Watch watch = Watch.config().withEventBus(new EventBusSyncImpl());
}
```

Then deploy your application with the system property:
```
java -Dcommons.config=/path/to/commons.config.yml -jar Application.jar
```

### B. Set the YAML path in your code
In your code:
```java
public static void main(String[] args) {
  Watch watch = Watch.config("/path/to/commons.config.yml").withEventBus(new EventBusSyncImpl());
}
```

## 3. Use your `Watch` to create configuration objects
Now that you have your `Watch` instance, you can use it to create configuration objects that (1) know how to parse your file, and (2) will react to file changes. Several file types are supported:
* [JSON](JSON-files)
* [Java .properties files](Java-.properties-files)
* [XML](XML-files)
* [YAML](YAML-files)
* [Entire directories](Directories)
* [A custom solution](Custom-files)

Here's a non-exhaustive example of how you can configure your application:

```java
public class Configurations {
  
  public static final ConfigurationPropertiesImpl database;
  public static final ConfigurationJsonCollectionImpl<List<PagePermission>> pagePermissions;
  public static final ConfigurationXmlImpl<User> adminUser;
  public static final ConfigurationDirectoryImpl clientProperties;

  static {
    EventBus eventBus = new EventBusSyncImpl();
    Watch watch = Watch.config().withEventBus(eventBus);    

    database = watch.properties("database");
    adminUser = watch.xml("users").mappedTo(User.class);
    pagePermissions = watch.json("page-permissions").mappedTo(new TypeReference<List<PagePermission>>() {});
    clientProperties = watch.directory("client-properties");
  }
}
```