Welcome to the MySQLHelper wiki!

Constructor

`MySQLInstance(Plugin pluginInstance,String host, Integer port, String dataBase, String username, String password)`


To send a  statement

`public void sendStatement(String statementToExecute)`

To return a CompleteableFuture<ResultSet> from database

`public CompletableFuture<ResultSet> getResult(String path)`

To use it call this method

`getResult(path).thenAccept(result ->{
            //Code here
        });`

