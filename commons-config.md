## Usage ##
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

  /* To watch some other single file, use ConfigurationFileImpl */
  public static final ConfigurationFileImpl customConfig;

  /* To watch an entire directory, use ConfigurationDirectoryImpl */
  public static final ConfigurationDirectoryImpl clientProperties;

  static {
    eventBus = new EventBusSyncImpl();
    database = Watch.properties("/path/to/db.properties").pollingEvery(60, TimeUnit.SECONDS).withEventBus(eventBus);
    users = Watch.json("/path/to/users.json").pollingEvery(5, TimeUnit.MINUTES).withEventBus(eventBus);
    pagePermissions = Watch.xml("/path/to/page-permissions.xml").pollingEvery(10, TimeUnit.MINUTES).withEventBus(eventBus);
    customConfig = Watch.file("/path/to/custom.csv").pollingEvery(10, TimeUnit.MINUTES).withEventBus(eventBus);
    clientProperties = Watch.directory("/path/to/directory").pollingEvery(45, TimeUnit.SECONDS).withEventBus(eventBus);
  }
}
```

### ConfigurationPropertesImpl ###
```java
public class Database implements ConfigurationEventSubscriber {

  public Database() {
    Configurations.eventBus.register(this);
  }

  public int getNumConnections() {
    return Configurations.database.getInt("num.connections", 100);
  }

  @Override
  public File reloadOnChangesTo() {
    return Configurations.database.getSource();
  }

}
```

### ConfigurationDirectoryImpl ###
Let's say you maintain a directory of configuration files. For example, your application supports client-specific configurations in a directory structure like this:
```
clients/
  hewlett-packard.properties
  ibm.properties
  microsoft.properties
```

```java
public class ClientProperties implements {
  
  private final Map<String, ConfigurationPropertiesImpl> clientProperties;

  public ClientProperties() {
    return Configurations.eventBus.register(this);
  }

  public String getCompanyName(String clientName) {
    return Configurations.clientProperties.get(clientName).getString("company.name");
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