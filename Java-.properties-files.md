The following example shows you how to use Java .properties configuration files in your application.

### 1. Write your .properties configuration file(s)
```properties
# database.properties
db=client
host=db.mydomain.com
username=admin
password=adm1n_s3cr3t
```

### 2. Reference the .properties files in your master YAML
Select how often you want the files to be polled.
```yaml
# commons.config.yml
master:
  poll-every: 60
  poll-every-unit: 'seconds'
  pool-size: 10

files:
  db:
    file: '/path/to/database.properties'
    poll-every: 1
    poll-every-unit: 'hour'
```

### 3. On application startup, create your configuration objects
```java
public class Configurations {

  public static final ConfigurationPropertiesImpl db;

  static {
    EventBus eventBus = new EventBusSyncImpl();
    Watch watch = Watch.config("/path/to/commons.config.yml").withEventBus(eventBus);    

    db = watch.properties("db");
  }
}
```

### 4. Use your configuration objects throughout your code
The .properties files will be polled as often as configured in the master YAML. When the .properties file is updated, the following poll will update the object. Configure your application on the fly!

```java
public static void main(String[] args) {
  String database = Configurations.db.getString("db");
  String host = Configurations.db.getString("host");
  Connection connection = createConnection(database, host);
  String username = Configurations.db.getString("username");
  String password = Configurations.db.getString("password");
  query(connection, username, password);
}
```