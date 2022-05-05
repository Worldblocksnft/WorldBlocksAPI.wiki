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
Serializable classes must contain two methods:

```java
public Map<String, Object> serialize()

public static Object deserialize(YamlFile yamlFile, String path)
```
The object in the deserialize method must be the exact class that you are trying to deserialize.

Example:
```java
 @Override
    public Map<String, Object> serialize() {
        Map<String, Object> map = new HashMap<>();
        map.put("id", material);
        map.put("data", data.intValue());
        map.put("name", name);
        map.put("lore", lore);
        List<String> itemFlags = new ArrayList<>();
        for (ItemFlag itemFlag : getItemFlags()) {
            itemFlags.add(itemFlag.name());
        }
        map.put("flags", itemFlags);
        if (enchantments != null) {
            for (Pair<Enchantment, Integer> pair : enchantments) {
                map.put("enchantments." + pair.getKey().getKey().getKey(), pair.getValue());
            }
        }

        return map;
    }

    public static Item deserialize(YamlFile yamlFile, String path) {
        YamlConfiguration c = yamlFile.getConfig();
        ItemBuilder build = Item.builder();
        build.material(c.getString(path + ".material"));
        if (c.contains(path + ".data")) {
            build.data((byte) c.getInt(path + ".data"));
        }
        if (c.contains(path + ".name")) {
            build.name(c.getString(path + ".name"));
        }
        if (c.contains(path + ".lore")) {
            build.lore(c.getStringList(path + ".lore"));
        }

        if (c.contains(path + ".flags")) {
            List<ItemFlag> itemFlags = new ArrayList<>();
            for (String flagString : c.getStringList(path + ".flags")) {
                try {
                    ItemFlag itemFlag = ItemFlag.valueOf(flagString.toUpperCase());
                    itemFlags.add(itemFlag);
                } catch (IllegalArgumentException e) {

                }
            }
            build.itemFlags(itemFlags);
        }

        if (c.contains(path + ".enchants")) {
            List<Pair<Enchantment, Integer>> enchantList = new ArrayList<>();
            for (String enchantKey : c.getConfigurationSection(path + ".enchants").getKeys(false)) {
                Enchantment enchantment = Enchantment.getByKey(NamespacedKey.fromString(enchantKey));
                if (enchantment == null) {
                    continue;
                }

                enchantList.add(new Pair<>(enchantment, c.getInt(path + ".enchants." + enchantKey)));
            }
            build.enchantments(enchantList);
        }

        return build.build();
    }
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