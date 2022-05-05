# YAML Configuration
WorldBlocksAPI includes a YAML file and serialization library. Creating a YAML file:
```java
YamlFile yamlFile = new YamlFile(String fileName, String filePath, String folder, Plugin plugin);
```

## Inserting Values
Data can be inserted into YamlFiles as Configuration values

```java
Configuration.loadConfig(YamlFile yamlFile, Configuration... values);
```

## Serialization
YamlFile supports the use of custom object serialization. To allow Objects to be serialized, extend the Serializable abstract class and register it:

```java
Serialization.registerSerializable(Class<? extends Serializable> clazz);
```
## Implementation
It is advised to use the Configuration as an enum, example:

```java
public enum Config implements Configuration {

    SQL_ENABLED("sql.enabled", false),
    SQL_USERNAME("sql.username", "root"),
    SQL_PASSWORD("sql.password", "password"),
    SQL_PORT("sql.port", 3306),
    SQL_DATABASE("sql.database", "database"),
    SQL_HOST("sql.host", "localhost"),
    SAVE_INTERVAL("user.save-interval", 300),
    KILL_REWARD("user.kill-reward", 25D),
    DEATH_FINE("user.death-fine", 0D);

    private final String path;
    private Object value;

    Config(String path, Object value) {
        this.path = path;
        this.value = value;
    }
}
```
Objects that are not supported by Yaml as default can extend Serializable to be supported