<h3>WorldBlocksAPI contains a simple API for handling BungeeCord interactions.</h3>
<br>
<p>BungeeCord Methods can be accessed from the BungeeUtil class. The class is marked with the @Utility annotation, all methods are static</p>
<br>
<p>Sending Players to a new server</p>
```java
BungeeUtil.send(Player player, String serverName);```
<br>
<p>Sending Player to a new server (without player object)</p>
```java
BungeeUtil.send(String playerName, String serverName);```
<br>
<p>Get the Server Name</p>
```java
BungeeUtil.getServer();```
<p>Returns: CompleteableFuture<String></p>
