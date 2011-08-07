# Amqphp Persistent Connections

Persistent connection support was introduced after version 0.9.0 in response to a request from the RabbitMQ mailing list.  The idea of and motivation for persistent Amqp connections is basically the same as for persistent database connections, for example by using `mysql_pconnect`.  By using the `STREAM_CLIENT_PERSISTENT` flag in the [stream socket connect](http://www.php.net/stream_socket_client) function you can set up a connection that doesn't close once the *current web request* completes, therefore you avoid the deconnection / reconnection overhead.  Amqphp's persistence extension allows you to persist the state of an open amqp connection, including any open channels and consumers, and the reinstate all of these objects from cache on subsequent requests.

Amqphp has 2 different persistence methods, these use the same underlying implementation, but are targeted at different use cases and require a slightly different implementation.  I'll outline these 2 methods next.


## Automatic Persistence

Automatic persistence is the easiest method to implement, in fact in most cases I expect this is what people will use.  With this method, you have to specify a persistence helper implementation and the API makes connecting / reconnecting to the Amqp server "invisible".



    // Connect / Reconnect
    $conn = new pconn\PConnection($params);
    $conn->connect();
    $conn->setPersistenceHelperImpl('\\amqphp\\persistent\\FilePersistenceHelper');
    // ...Use $conn in some way
    $conn->sleep();


Notice how, in this method, you always create a new PConnection object, the logic required to detect and re-use existing connections is hidden inside the connect() method.  The connection metadata is written the cache when you call `$conn->sleep()`, so the user needs to make sure this gets called exactly once in every web request.  Similarly, the user needs to make sure that the connection isn't used after the call to `sleep()`, otherwise the *next* request which uses this connection may experience issues.

## Manual Persistence

With this method, the user must take responsibility to call `serialize()` and `unserialize()` themselves (PConnection and other Amqphp classes implement the built-in `\Serializable` interface).

    // Load serialized connection, maybe from a file
    if ($serialized) {
        // Call to $conn->connect() happens automatically in here
        $conn = unserialize($serialized);
    } else {
        $conn = new PConnection($params);
        $conn->connect();
    }
    // ...Use $conn in some way
    file_put_contents('cache.txt', serialize($conn));

The same caveat regarding the use of the connection after serialization applies to this method as well.