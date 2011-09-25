# Chapter 3 - Sending messages.

Amqp applications that send  messages are called "producers", although
a single application can both produce and consume messages at the same
time.  Producing means sending a message to the broker, there are ways
of getting the broker to respond either in cases where a message fails
or  cannot  be  immediately  delivered, or  by  acknowledging  message
receipt.


## Basic Usage

The basic  steps to publish a  message follow the same  pattern as the
steps  to send  any  Amqp message,  the  only difference  is that  you
specify   the  message  content   as  the   third  parameter   to  the
`\amqphp\Channel` factory:

    // $chan is an \amqphp\Channel object
    $params = array('content-type' => 'text/plain',
        'content-encoding' => 'UTF-8',
        'routing-key' => 'my-rk',
        'exchange' => 'my-ex');
    $message = $chan->basic('publish', $params, '..message content..');
    $chan->invoke($message);




[Previous Chapter : API Overview](Api)

[Next Chapter : A simple message reader](Receiving)

[Documentation home](Documentation)