### WorldBlocksAPI contains a simple API for handling BungeeCord interactions.
<br>
BungeeCord Methods can be accessed from the BungeeUtil class. The class is marked with the @Utility annotation, all methods are static

<br></br>

Sending Players to a new server
```java
BungeeUtil.send(Player player, String serverName);
```

Sending Player to a new server (without player object)
```java
BungeeUtil.send(String playerName, String serverName);
```

Get the Server Name
```java
BungeeUtil.getServer();
```
Returns: CompletableFuture<String>
