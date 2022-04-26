You can convert items to and from strings with NBT support with the following methods.
```java
String s = SerializationUtils.serializeItem(ItemStack);
ItemStack i = SerializationUtils.deserializeItem(String);
```