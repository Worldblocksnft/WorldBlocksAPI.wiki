### This page will document all you need to know about the usage of the database module.
As a small note, all methods in this API can be run asynchronously, and are mostly thread-safe.
Firstly, you'll have to get the WorldblocksAPI instance by using the following method: \
This class will allow you to access all modules contained within the Worldblocks API, either 1st/3rd party.
```java
WorldblocksAPI api = WorldblocksAPI.getAPI();
```
Then, you'll have to get the Database Module from the API, this can be done with a single method.
```java
DatabaseModule dbModule = api.getDatabaseModule();
```
After this, to perform SQL queries you'll need the global SQLClient. This will allow you to to SQL in multiple plugins without having to manage connections. \
This SQLClient will only be instantiated **ONCE** regardless of how many times you call the method.
```java
SqlClient sql = dbModule.getSqlClient(ip, port, dbName, username, password);
```
Then, to get the pre-coded player data handler you'll need to perform another method with this SqlClient.
```java
PlayerDataHandler pdata = dbModule.getPlayerDataHandler(tableName, sql);
```
This concludes all of the important elements needed to get started using the Worldblocks database API.

### Creating a table.
To create a table using the database api, you can perform a method from the sqlclient after initial instantiation.
```java
sql.createTable(table name, PostgresColumn... columns);
```
You'll need to define a new instance of the postgres column, which is an object with a string and a data type for each column in the table. \
Consider that each table will **always** use the first column entered as the primary key, and you will need to run checks to ensure no conflicts.

### Adding a column to a table
You can add columns to tables after they've been created using a method in the sqlclient.
```java
sql.addColumnToTable(table, column name, PostgresType type);
```
Ensure this method is not called if a column already exists in the table, it will throw an exception.

### Inserting & Updating entries in the table.
When adding data into the table for the first time, use the insertData method within the SQLClient. \
For any subsequent data edits (where a primary key already exists) use the updateData method. \
You can check if a primary key exists in the table by using the keyExists() method in the SQLClient. \
This is automatically handled for you inside of the playerdata handler.
```java
if (!sql.keyExists(table, column id, key)) {
     sql.insertData(table, new PostgresData("uuid", uuid.toString()));
} else {
     sql.updateData("uuid", uuid.toString(), table, new PostgresData("uuid", uuid2.toString());
}
```

### Deleting entries from a table.
This can be done with the deletedata method from the sqlclient.
```java
sql.deleteData(table, column id, key);
```

### Adding data to the player data handler.
To add any data with any key to a players playerdata through the playerdata handler use the following method. \
The playerdata handler is only built to handle text data types, I recommend using json to store values in this system.
```java
pdata.addValueToPlayer(UUID/Player Object, key, data value);
```

### Getting data from a player.
To get the cached playerdata from a player, use the following methods, if the data doesn't exist in the cache, it will be fetched from the database.
```java
PlayerDataCache pcache = pdata.getCachedData(UUID / Player Object);
Object data = pcache.getData(key);
```

### Making the playerdata automatically update every (x) seconds.
```java
PlayerDataCache pcache = pdata.getCachedData(UUID / Player Object);
pcache.setUpdating(plugin, sqlclient, table, seconds);
```