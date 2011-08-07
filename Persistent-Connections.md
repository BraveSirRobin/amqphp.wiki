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

## What gets persisted?

The following items are, or can be placed in to the PConnection cache:

 * Connections - obviously, these are the PConnection objects.
 * Channels.  When you call `PConnection->openChannel()` you get back an instance of `PChannel`, unless you specifically close this channel before the end of the request, this will be written to cache, and therefore automatically available to use in the next request.
 * Consumers.  If you start a consumer on a channel, and the consumer implements the `\Serializable` interface, and you don't remove this consumer before the end of the request, the consumer will be persisted along with the PConnection and PChannel, therefore the consumer will still be present in the next request when you call `new PConnection` or `unserialize($serialized)`.
 * Method objects, i.e. instances of `\amqphp\wire\Method`.  Because of the multi-channel / multiplexing nature of the Amqp protocol, it's possible for there to be incomplete or undelivered messages at the point that a PConnection is serialized, in this case these Methods are serialized so that they are available during the next request.
 * Reader objects, i.e. instances of `\amqphp\wire\Reader`.  Sometimes, a single incoming Amqp message is split over 2 calls to the underlying `read()` function, therefore we have to store the incomplete message so that it's available to be *"finished"* the next time `read()` gets called.  If there's an incomplete message inside the PConnection when it gets serialized, this is persisted so that it's available the next time round.

All of these components are serialized, if required, when you call `serialize($conn)` or `$conn->sleep()`, the implementation automatically detects elements which need saving, regardless of the persistence mode you're using.