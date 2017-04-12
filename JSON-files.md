The following example shows you how to user JSON configuration files in your application.

### 1. Define your configuration objects
These are the objects created from your JSON file. You may want to manually map fields with `@JsonProperty`.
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

### 2. Write your JSON configuration file(s)
These configuration files can be changed during runtime. During the next time the JSON file is polled, the object associated with the file is updated
```json
// database.json
{
  "db": "clients",
  "host": "db.mydomain.com"
}
```
```json
// clients.json
[
  {
    "username": "admin",
    "password": "adm1n_s3cr3t"
  },
  {
    "username": "service_a",
    "password": "s3rv1c3_a_s3cr3t"
  },
  {
    "username": "service_b",
    "password": "s3rv1c3_b_s3cr3t"
  }
]
```

### 3. Reference the JSON files in your master YAML
Select how often you want the files to be polled.
```yaml
# commons.config.yml
master:
  poll-every: 60
  poll-every-unit: 'seconds'
  pool-size: 10

files:
  db:
    file: '/path/to/database.json'
    poll-every: 1
    poll-every-unit: 'hour'

  creds:
    file: '/path/to/credentials.json'
    poll-every: 5
    poll-every-unit: 'minutes'
```

### 4. On application startup, create your configuration objects
```java
public class Configurations {

  public static final ConfigurationJsonImpl db;
  public static final ConfigurationJsonCollectionImpl<List<Credentials>> creds;

  static {
    EventBus eventBus = new EventBusSyncImpl();
    Watch watch = Watch.config("/path/to/commons.config.yaml").withEventBus(eventBus);    

    db = watch.json("db").mappedTo(Database.class);
    creds = watch.json("creds").mappedTo(new TypeReference<List<Credentials>>() {});
  }
}
```

### 5. Use your configuration objects throughout your code
The JSON files will be polled as often as configured in the master YAML. When the JSON file is updated, the following poll will update the object. Configure your application on the fly!

```java
public static void main(String[] args) {
  String database = Configurations.db.getDatabase();
  String host = Configurations.db.getHost();
  Connection connection = createConnection(database, host);
  Credentials credentials = Configurations.creds
    .stream()
    .filter(c -> c.getUsername().equals("admin"))
    .findFirst()
    .get();
  query(connection, credentials.getUsername(), credentials.getPassword());
}
```