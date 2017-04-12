The following example shows you how to user XML configuration files in your application.

### 1. Define your configuration objects
These are the objects created from your XML file.
```java
@XmlRootElement
public class Database {
  @XmlAttribute(name="db")
  private String database;
  private String host;
  private List<Credentials> credentialList;
  /* getters and setters for each field */
}

public class Credentials {
  private String username;
  private String password;

  /* getters and setters for each field */
}
```

### 2. Write your XML configuration file(s)
```xml
<!-- database.xml -->
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<database>
  <db>client</db>
  <host>db.mydomain.com</host>
  <credentialList>
    <credentials>
      <username>admin</username>
      <password>adm1n_s3cr3t</password>
    </credentials>
    <credentials>
      <username>service_a</username>
      <password>s3rv1c3_a_s3cr3t</password>
    </credentials>
    <credentials>
      <username>service_b</username>
      <password>s3rv1c3_b_s3cr3t</password>
    <credentials>
  </credentialList>
</database>
```

### 3. Reference the XML files in your master YAML
Select how often you want the files to be polled.
```yaml
# commons.config.yml
master:
  poll-every: 60
  poll-every-unit: 'seconds'
  pool-size: 10

files:
  db:
    file: '/path/to/database.xml'
    poll-every: 1
    poll-every-unit: 'hour'
```

### 4. On application startup, create your configuration objects
```java
public class Configurations {

  public static final ConfigurationXmlImpl<Database> db;

  static {
    EventBus eventBus = new EventBusSyncImpl();
    Watch watch = Watch.config("/path/to/commons.config.yml").withEventBus(eventBus);    

    db = watch.xml("db").mappedTo(Database.class);
  }
}
```

### 5. Use your configuration objects throughout your code
The JSON files will be polled as often as configured in the master YAML. When the JSON file is updated, the following poll will update the object. Configure your application on the fly!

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