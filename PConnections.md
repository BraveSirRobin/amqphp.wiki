# Chapter 7 - persistent connections

# Amqphp Persistent Connections

Persistent connection  support was  introduced after version  0.9.0 in
response to a request from the RabbitMQ mailing list.  The idea of and
motivation for  persistent Amqp connections  is basically the  same as
for   persistent   database   connections,   for  example   by   using
`mysql_pconnect`.  By using the `STREAM_CLIENT_PERSISTENT` flag in the
[stream    socket    connect](http://www.php.net/stream_socket_client)
function  you can  set up  a connection  that doesn't  close  once the
*current web request* completes,  therefore you avoid the deconnection
/ reconnection overhead for subsequent requests.  Amqphp's persistence
extension allows you to persist  the state of an open amqp connection,
including  any open channels  and consumers.   Amqphp has  2 different
persistence methods, these use the same underlying implementation, but
are targeted at  different use cases and require  a slightly different
implementation.  I'll outline these 2 methods next.


## Automatic Persistence

Automatic persistence is  the easiest method to implement,  in fact in
most cases I  expect this is what people will  use.  With this method,
you have  to specify a  persistence helper implementation and  the API
makes connecting / reconnecting to the Amqp server "invisible".



    // Connect / Reconnect
    $conn = new pconn\PConnection($params);
    $conn->connect();
    $conn->setPersistenceHelperImpl('\\amqphp\\persistent\\FilePersistenceHelper');
    // ...Use $conn in some way
    $conn->sleep();


Notice  how, in  this  method,  you always  create  a new  PConnection
object, the  logic required to detect and  re-use existing connections
is  hidden inside the  connect() method.   The connection  metadata is
written to cache when you  call `$conn->sleep()`, so the user needs to
make  sure  this  gets  called  exactly once  in  every  web  request.
Similarly, the user needs to  make sure that the connection isn't used
after the call  to `sleep()`, otherwise the *next*  request which uses
this connection may experience issues.

## Manual Persistence

With  this   method,  the  user  must  take   responsibility  to  call
`serialize()`  and `unserialize()`  themselves (PConnection  and other
Amqphp classes implement the built-in `\Serializable` interface).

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
 * Channels.  When you  call `PConnection->openChannel()` you get back
   an  instance  of `PChannel`,  unless  you  specifically close  this
   channel  before the end  of the  request, this  will be  written to
   cache,  and therefore automatically  available to  use in  the next
   request.
 * Consumers.  If you start a  consumer on a channel, and the consumer
   implements the `\Serializable` interface, and you don't remove this
   consumer  before the  end  of  the request,  the  consumer will  be
   persisted along  with the  PConnection and PChannel,  therefore the
   consumer will  still be present in  the next request  when you call
   `new PConnection` or `unserialize($serialized)`.
 * Method objects,  i.e. instances of  `\amqphp\wire\Method`.  Because
   of the  multi-channel / multiplexing  nature of the  Amqp protocol,
   it's possible for there to be incomplete or undelivered messages at
   the  point that  a PConnection  is serialized,  in this  case these
   Methods are serialized  so that they are available  during the next
   request.
 * Reader   objects,    i.e.   instances   of   `\amqphp\wire\Reader`.
   Sometimes, a single incoming Amqp  message is split over 2 calls to
   the underlying  `read()` function, therefore  we have to  store the
   incomplete message  so that it's  available to be  *"finished"* the
   next time  `read()` gets called.  If there's  an incomplete message
   inside the  PConnection when it gets serialized,  this is persisted
   so that it's available the next time round.

All of  these components  are serialized, if  required, when  you call
`serialize($conn)`    or    `$conn->sleep()`,    the    implementation
automatically detects  elements which  need saving, regardless  of the
persistence mode you're using.

## Real world usage, pitfalls, gotchas

Persistent connections  can be  confusing to work  with at  first, and
there are circumstances where  it's possible for unusual and unwelcome
behavior to occur,  so this section runs through  some basic concepts,
guidelines, and easy-to-make mistakes.

### PConnections are *Per process*

PConnections are only useful in  web servers, and web servers normally
have  many  "worker  processes",  therefore each  connection  will  be
present  in  each  worker   process.   If  your  application  opens  2
persistent connections, say to rabbit1 and rabbit2, and the web server
has a maximum of 10 worker processes, you'll eventually end up with 10
* 2 Amqp connections, 2 in each process.

The  most immediate and  important note  here regards  the use  of the
Manual Persistence  mechansim - you,  the user _MUST_ ensure  that the
cache is performed on a _per process_ basis.  Specifically, the simple
example above  is *wrong*, a  correct implementation should  look like
this:

    // Load serialized connection, maybe from a file
    if ($serialized) {
        // Call to $conn->connect() happens automatically in here
        $conn = unserialize($serialized);
    } else {
        $conn = new PConnection($params);
        $conn->connect();
    }
    // ...Use $conn in some way
    // !!!!Make sure that each worker process has it's own cache!!!
    $fileName = 'cache-' . getmypid() . '.txt';
    file_put_contents($fileName, serialize($conn));

Notice  how the  current  process ID  is  included in  the file  name,
without this process  B will pick up the cache  from process A, assume
that this  applies to  process A and  trigger errors.  The  same thing
applies to Automatic persistence mode, but the built-in handlers (File
and APC based) do this for you.



### Automatic Persistence still requires code to handle re hydrated connections

Consider the following naive code, which uses automatic persistence:

    // Connect / Reconnect
    $conn = new pconn\PConnection($params);
    $conn->connect();
    $conn->setPersistenceHelperImpl('\\amqphp\\persistent\\FilePersistenceHelper');
    $chan = $conn->openChannel()
    // ...Use $conn and $chan in some way
    $conn->sleep();

In this instance, $chan is never closed, meaning that you're opening a
new channel  on every request, eventually, you'll  overwhelm your Amqp
broker  with  duplicate  channels.   Therefore, any  code  which  uses
PConnections  must  check for  existing  Channels  / Consumers  before
creating new ones.  You can use `PConnection->getPersistenceStatus()`,
`PConnection->getChannels()`,  `PChannel->getConsumerTags()`  to check
the existing state of the connection.


### Remember to cancel non-persistent consumers

If you start a non-persistent consumer during a web request, make sure
that you call remove that consumer by returning 'amqp\CONSUMER_CANCEL'
from  your  Consumer  implementation  or  by  closing  the  underlying
PChannel.  Failure  to do  so will mean  that the broker  will deliver
messages  that   the  PConnection  doesn't  expect,   and  trigger  an
unrecoverable error.


### Be careful with persisted consumers

The Amqphp persistence implementation can save open consumers, however
doing so  can lead to  unusual and /  or undesired behavior.   If your
application needs to read messages from the Amqp broker, It's probably
worth trying to use a persistent channel and the `basic.get` Amqp call
rather than having a persistent  consumer.  If you do use a persistent
consumer, make sure  that you set a low  `prefetch-count` and possibly
use `channel.flow`  in your serialize  / unserialize routines  so that
the broker  knows not to deliver  any messages when  the connection is
unreachable (i.e. between web requests).

Consider a scenario where a quiet web server (1 req. per minute, say) has an open consumer which has a large prefect count, say 500, and consider the following sequence of events:

 1.  A  request is  handled, therefore it's  59 seconds  until another
 request comes along (59 seconds before the PConnection containing the
 open consumer will become 'alive' again).
 2.  A  1000 messages  are published, RabbitMQ  delivers 500  of these
 messages to  the Persistent connection, which has  another 58 seconds
 to wait before it "wakes up" again.
 3.  The other  500 Messages are delivered to  another consumer, which
 responds immediately.  The remaining  500 messages are still stuck in
 the  other connection,  which has  57 seconds  to go  before  it does
 anything, so these messages will have to wait.
 4.  57 seconds later, the PConnection is woken up when triggered by a
 web request and reads (and acks) all 500 Messages.

I can  think of lots of  situations where the above  would cause major
issues,  in fact  this can  get  even worse,  consider an  alternative
scenario to point 4 above:

 4.  57 seconds  later, the PConnection is woken  up, but for whatever
 reason it doesn't call `PConnection->select()` or use the `EventLoop`
 to  receive messages.   In  instead,  the connection  sets  up a  new
 channel  by  calling the  `channel.open`  amqp  method.  This  method
 requires  a  response,  so  the  PConnection reads  all  500  pending
 messages  from the  underlying  TCP connection,  saves  these to  the
 undelivered messages queue, and goes through the serialize routine.
 5.  60 seconds  later (remember, we're doing one  request a minute..)
 the   PConnection   is  again   woken   up,   and   the  code   calls
 `PConnection->select()`  and  receives  (and  acks) all  500  pending
 messages.   2  minutes has  now  elapsed  since  these messages  were
 published.

This alternative scenario isn't only bad because there's an additional
minute to wait before the messages are acked, but also because all 500
messages  will be  saved  in  to connection  cache.   Recall from  the
section above  that undelivered messages are persisted  along with the
connection, so  the messages that are  acked in step 5  have spent one
minute waiting to  be read, and once minute  sat in PConnection cache.
If these messages are large, this may start causing problems with your
Cache.

[Previous Chapter: RabbitMQ Extensions](RabbitExtensions)

[Documentation home](Documentation)
