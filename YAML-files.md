The following example shows you how to user YAML configuration files in your application.

### 1. Define your configuration objects
These are the objects created from your YAML file. You may want to manually map fields with `@JsonProperty`.
```java
public class Database {
  @JsonProperty("db")
  private String database;
  private String host;

  /* getters and setters for each field */
}

public class Credentials {
  private String username;
  private String password;

  /* getters and setters for each field */
}
```

### 2. Write your YAML configuration file(s)
```yaml
# database.yml
db: 'clients'
host: 'db.mydomain.com'
```
```yaml
# clients.yml
- username: 'admin'
  password: 'adm1n_s3cr3t'

- username: 'service_a'
  password: 's3rv1c3_a_s3cr3t'

- username: 'service_b'
  password: 's3rv1c3_b_s3cr3t'
```

### 3. Reference the YAML files in your master YAML
Select how often you want the files to be polled.
```yaml
# commons.config.yml
master:
  poll-every: 60
  poll-every-unit: 'seconds'
  pool-size: 10

files:
  db:
    file: '/path/to/database.yml'
    poll-every: 1
    poll-every-unit: 'hour'

  creds:
    file: '/path/to/credentials.yml'
    poll-every: 5
    poll-every-unit: 'minutes'
```

### 4. On application startup, create your configuration objects
```java
public class Configurations {

  public static final ConfigurationYamlImpl<Database> db;
  public static final ConfigurationYamlCollectionImpl<List<Credentials>> creds;

  static {
    EventBus eventBus = new EventBusSyncImpl();
    Watch watch = Watch.config("/path/to/commons.config.yml").withEventBus(eventBus);    

    db = watch.yaml("db").mappedTo(Database.class);
    creds = watch.yaml("creds").mappedTo(new TypeReference<List<Credentials>>() {});
  }
}
```

### 5. Use your configuration objects throughout your code
The YAML files will be polled as often as configured in the master YAML. When the YAML file is updated, the following poll will update the object. Configure your application on the fly!

```java
public static void main(String[] args) {
  String database = Configurations.db.getValue().getDatabase();
  String host = Configurations.db.getValue().getHost();
  Connection connection = createConnection(database, host);
  Credentials credentials = Configurations.creds
    .getValue()
    .stream()
    .filter(c -> c.getUsername().equals("admin"))
    .findFirst()
    .get();
  query(connection, credentials.getUsername(), credentials.getPassword());
}
```