#Amqphp API overview

This  section introduces  the  key API  components  of the  **Amqphp**
library  and explains their  usage.  Note  that **Amqphp**  is written
using namespaces (the root namespace is \amqphp)


## Main API classes

  * `\amqphp\Connection`.   Represents a connection  to a  single Amqp
    broker, contains the underlying TCP resource and a variable number
    of Amqp Channels.
  * `\amqphp\Channel`.  Represents an  Amqp channel, these objects are
    created  by  calling  `\amqphp\Connection->openChannel()` and  are
    stored in the Connection thereafter.  The `Channel` class uses the
    PHP `__call` method  as a factory for creating  Amqp messages, and
    has an `invoke` method that sends messages to the broker.
  * `\amqphp\Factory`.   A   helper  class   which  can  be   used  to
    externalise  broker and client  configuration.  Amqp  clients must
    configure the broker using Amqp methods, and this class provides a
    means of externalising this configuration.
  * `\amqphp\Method`.  An object that  contains a single Amqp message,
    whether incoming (received from broker) or outgoing (to be sent to
    broker).   A  pretty  simple  class  with getField  /  setField  /
    getContent / setContent being the most commonly used functions.
  * `\amqphp\Consumer`.   An interface that  defines operations  for a
    consumer callback  class.  Objects of  this interface are  the end
    point   for  messages   that  are   delivered  to   Amqp  consumer
    application.
  * `\amqphp\EventLoop`.  Implements consumer routines that listen for
    incoming messages.  The  basic behaviour is to block  and wait for
    incoming messages  indefinitely, this behaviour can  be tweaked by
    setting an *exit strategy*


## Basic API uage.

Basic  setup and  common methods,  please  see the  section below  for
details  on  how  to  avoid  boilerplate code  by  using  the  Factory
component



### \amqphp\Connection

Basic  configuration  is  done  by  passing  an  assoc  array  to  the
contructor,   the  broker   connection  is   established   by  calling
`connect()`, and torn down  by calling `shutdown()`.  The `shutdown()`
method closed the Amqp connection and the underlying TCP connection.

    $conn = new \amqphp\Connection ($connectionParams); // object is configured
    $conn->connect(); // connect to broker
    // .. $conn is connected, do work, then ..
    $conn->shutdown(); // You're now disconnected from the broker


### \amqphp\Channel

Channels  are  created  by  calling  `openChannel()`  on  a  connected
`\amqphp\Connection` object.  Most  communication with the broker goes
via. the Channel, the basic call sequence is this:

    $chan = $conn->openChannel(); // Opens new Amqp channel on $conn connection
    $method = $conn->queue('declare', array('queue-name' => 'my-queue'));
    $response = $chan->invoke($method);


The 2  main uses of Channel  objects are to create  and send messages,
the second and third lines of this example do this.  The Channel class
defines an  `__call` *magic  method*, and this  acts as a  factory for
creating messages, the basic usage pattern this this:

    $response = $conn->$class($method, array(/* assoc args */));

Allowable values for  `$class` and `$method` are defined  by the [Amqp
protcol
definition](http://www.rabbitmq.com/resources/specs/amqp0-9-1.xml) and
are *imported*  in to  Amqphp when you  build the project  using Phing
(see section on the Concepts page for details of code generation).