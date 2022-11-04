### Creating an Instance

```java
DatabaseClient mysqlClient = new DatabaseClient(DriverType.MYSQL, new DatabaseCredentials("host", "database", "root", "password"));
```

### Updating the Database

```java
int rowAltered = mysqlClient.update("INSERT INTO PlayerData (uuid, coins) VALUES (?, ?) ON DUPLICATE KEY UPDATE coins = coins + ?;", (statement) -> {
	preparedStatement.setString(1, String.valueOf(player.getUniqueId()));
	preparedStatement.setInt(2, 5);
	preparedStatement.setInt(3, 5);	
});
```

### Querying the Database

Instead of using the traditional ResultSet that throws all those icky exceptions and has to be cleaned up after use (which also throws an exception...like what?), I opted to create a wrapper, QueryResults, that you can use without having to worry about try/catch boilerplate.  It has most of the same functions as a ResultSet too.

```
QueryResults resultSet = mysqlClient.query("SELECT * FROM PlayerData;");
while (resultSet.next())
	// do something
```

### Submitting Command Batches to the Database

```java
List<Player> players = ...;
int[] batchRowsAltered = mysqlClient.executeBatch("INSERT INTO PlayerData (uuid, coins) (?, ?);", (statement) -> {
	for (Player player : player)
	{
		statement.setString(1, player.getUniqueID());
		statement.setInt(2, 50);
		statement.addBatch();
	}
});
```

### Shutting Down

Always remember to properly close the client when you no longer need it.

```java
mysqlClient.shutdown();
```

