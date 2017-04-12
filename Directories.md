Let's say that instead of watching a single file, you want to watch an entire directory and have your code react when the contents of the directory change. Let's take the following example:

### 1. Define your directory
```
clients/
  apple.css
  google.css
  paypal/
    venmo.css
    braintree.css
```

### 2. Reference the directory in your master YAML
Select how often you want the directory to be polled.
```yaml
# commons.config.yml
master:
  poll-every: 60
  poll-every-unit: 'seconds'
  pool-size: 10

files:
  clients:
    file: '/path/to/clients'
    poll-every: 4
    poll-every-unit: 'minutes'
```

### 3. On application startup, create your configuration object
```java
public class Configurations {

  public static final ConfigurationDirectoryImpl clients;

  static {
    EventBus eventBus = new EventBusSyncImpl();
    Watch watch = Watch.config("/path/to/commons.config.yml").withEventBus(eventBus);    

    db = watch.directory("clients");
  }
}
```

### 4. Use your configuration objects throughout your code
The directory will be polled as often as configured in the master YAML. When files within the directory are created, updated, or deleted, the following poll will update the object. Configure your application on the fly!

```java
public static void main(String[] args) {
  File google = Configurations.clients.getValue().get("google.css");
  File venmo = Configurations.clients.getValue().get("paypal/venmo.css");
  File braintree = Configurations.clients.getValue().get("paypal/braintree.css");
}
```