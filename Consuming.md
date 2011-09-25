# Chapter 5 - Consuming messages


## Introduction

The previous chapter showed one  way of receiving messages in Amqp, by
using  the basic.get  command.   Whilst this  is  convenient it's  not
particularly efficient, because the server  has to wait for clients to
instruct  it to  send  messages (one  at  a time).   A more  efficient
solution would be  for the broker to deliver messages  at any time (as
soon as  they arrive),  and this is  what consuming is.   Consuming is
started by  a client  sending a basic.consume  method, this  tells the
broker that  it can deliver messages  to the client at  any time.  The
client then listens for incoming  messages, and responds to these with
basic.ack and basic.reject, as outlined in the previous chapter.


The requirement for the consumer to listen for incoming messages means
that   **Amqphp**   has   a   couple   of   different   *event   loop*
implementations.      An    *event     loop*    uses     the    system
[select](http://www.php.net/socket_select)   function   to  wait   for
incoming messages, as soon as  one arrives the select function returns
and  **Amqphp**  can  deliver   the  incoming  message.   Here's  some
pseudo-code for a very simple event loop

    fp = socket_open()
    while (true) {
        if (select(fp)) {
            // A message was received.
        }
    }

The key thing to note about the  event loop is that by default it will
block forever,  so if  you're consuming messages  on a web  server you
need  to be  careful that  this doesn't  happen.  **Amqphp**  uses the
notion of an "Exit Strategy" to control ways of exiting the loop.



## Basic consumer lifecycle

In order to consume,  you need a class which acts as  an end point for
deliveries, this  must be an instance of  `\amqphp\Consumer`.  You add
your consumer to  a channel (a channel can  have many consumers) using
the  `\amqphp\Channel->addConsumer($c)`  method,  or  by  embedding  a
`<consumer>` tag in your Factory XML configuration file.

Next, you need  to create an `\amqphp\EventLoop` object  to manage the
*event loop*  which will listen for incoming  messages.  The EventLoop
class  supports listening  to multiple  connections, so  you  can call
`\amqphp\EventLoop->addConnection($c)` for  as many broker connections
as you  need.  To  enter the  event loop, you  call `select()`  on the
EventLoop,  doing so  will  trigger **Amqphp**  to  start the  consume
session  on the broker.   One of  the `\amqphp\Consumer`  functions is
`getConsumeMethod()` - this must return a assoc array of basic.consume
properties, **Amqphp**  calls this  during the consume  setup sequence
and passes these to the broker, so you can customise the basic.consume
parameters on a per-consumer basis

It's  worth  noting  at this  point  that  the  API usage  pattern  is
different for  consuming that for sending simpler  amqp commands, this
is because the **Amqphp** API sends the low-level consume messages for
you.

Once the  consumer is  connected and the  event loop has  started, any
incoming  messages  will  be  delivered to  the  appropriate  consumer
object's `handleDelivery()` method.  The incoming message is passed in
as  the  first parameter,  this  is  a standard  `\amqphp\wire\Method`
object,  the  channel that  received  the  message  is in  the  second
parameter.  If  you chose in your basic.consume  params (returned from
Consumer->getConsumeMethod())  to ack the  incoming messages,  you can
return any of the following values:

  * \amqphp\CONSUMER_ACK -  this const is  a signal to the  Channel to
    respond with basic.ack (multiple=false)
  * \amqphp\CONSUMER_REJECT - this const is a signal to the Channel to
    respond with basic.reject (requeue=true)
  * \amqphp\CONSUMER_DROP - this  const is a signal to  the Channel to
    respond with basic.reject (requeue=false)
  * \amqphp\CONSUMER_CANCEL - this const is a signal to the Channel to
    respond with basic.cancel (no-wait=false)

The CONSUMER_CANCEL  const tells  **Amqphp** to send  the basic.cancel
message - this  stops a single consumer.  Note  that this only cancels
the  consume *session*  for that  one consumer,  other  consumers will
continue receiving  messages.  Once again,  this behaviour is  not the
same as the standard **Amqphp** API behaviour.


There's                           a                          [complete
example](https://github.com/BraveSirRobin/amqphp/blob/master/demos/demo-multi-consumer.php)
of how to consume messages in the **Amqphp** demos folder.



## Exit strategies.

Exit strategies are **Amqphp's** way  of making it easier to work with
event loops, these  are nothing to do with  the Amqp protocol, they're
purely a part of the Amqphp API.  The basic idea here is that, in many
cases, you don't want to sit  in an event loop indefinitely, you often
want to exit the loop, either under a certain set of circumstances, or
after a given period has elapsed.






[Previous Chapter : A simple message reader](Receiving)

[Next Chapter: RabbitMQ Extensions](RabbitExtensions)

[Documentation home](Documentation)