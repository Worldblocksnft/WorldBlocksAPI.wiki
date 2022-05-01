# Item Serialization
You can convert items to and from strings with NBT support with the following methods.
```java
String s = SerializationUtils.serializeItem(ItemStack);
ItemStack i = SerializationUtils.deserializeItem(String);
```
<br></br>

# Building Items
Items can be built using the Item Object. The Item class is annotated with the "@Builder" annotation from Lombok which automatically includes all class attributes.
<br></br>
Example:
```java
    //Example
    private void exampleItem() {
        Item exampleItem = Item.builder()
                .material("white_stained_glass_pane")
                .name("&fExample Name")
                .lore(
                        Arrays.asList(
                                "Line 1",
                                " ",
                                " &7&oLine 2"
                        )
                )
                .itemFlags(Arrays.asList(ItemFlag.HIDE_ATTRIBUTES, ItemFlag.HIDE_ENCHANTS))
                .enchantments(Collections.singletonList(new Pair<>(Enchantment.ARROW_INFINITE, 1)))
                .build();
    }
```
Items can be built to a Bukkit ItemStack
```java
ItemStack itemStack = exampleItem.toItemStack();
```