# AMQPHP User Documentation

## Introduction
AMQPHP is an Amqp implementation written in pure PHP (the clue's in the name!).  AMQPHP is written using namespaces (PHP 5.3+) and features an XSLT based code generation system.  Using code generation means that AMQPHP can more easily keep up with changes in the Amqp 0.9.1 protocol, for example exchange to exchange bindings in RabbitMQ can be supported without re-writing any PHP code.  AMQPHP can be used to write both Amqp producers and consumers, and can use SSL, with client certificates and peer-verification.


## Getting Started.
First you need to generate the Amqp protocol bindings, there's a PHP script to do this in the 'tools' subdirectory, simply  run the `generate-bindings.php` script and copy the generated code to the correct location.

`cd tools/`

`php generate-bindings.php`

`mv gencode ../`

You should now be able to run one of the test scripts, from the CLI it's probably best to run tests/forker.php - you can  manipulate the RabbitMQ connection parameters and the number of Proudcers / Consumers in the forker.xml config file.


## A Simple producer
Here's the minimum amount of code you need to send a message to a pre-existing message queue (Note that this file is [in the Github repo](https://github.com/BraveSirRobin/amqphp/blob/master/tests/most-basic-producer.php)):

    use amqp_091 as amqp;
    use amqp_091\protocol;
    use amqp_091\wire;

    require __DIR__ . '/../amqp.php';

    // Messages will be sent to this exchange
    $EX = 'unit-test-basic';

    // Basic RabbitMQ connection settings
    $config = array (
                     'username' => 'testing',
                     'userpass' => 'letmein',
                     'vhost' => 'robin'
                     );


    // Connect to the RabbitMQ server, set up an Amqp channel
    $conn = new amqp\Connection($config);
    $conn->connect();
    $chan = $conn->getChannel();

    // Prepare the 'header parameters' and message content - these will
    // be sent to RabbitMQ
    $publishParams = array('content-type' => 'text/plain',
                           'content-encoding' => 'UTF-8',
                           'routing-key' => '',
                           'mandatory' => false,
                           'immediate' => false,
                           'exchange' => $EX);
    $message = "You payload goes here!";

    // Create a Message object
    $basicP = $chan->basic('publish', $publishParams, $message);

    // Send the Message to the RabbitMQ broker using the channel set up earlier.
    $chan->invoke($basicP);


    $chan->shutdown();
    $conn->shutdown();
    echo "Test complete!\n";

This script will attempt to post a message to a RabbitMQ broker on `localhost:5672`, then gracefully disconnect from the broker.  The steps taken are as follows:

* Connect to the RabbitMQ broker, this is triggered by `$conn->connect()`.  In this step, the underlying TCP connection is established, the client/broker handshake is completed, and the connection is initialised.  Once this step has completed, you've got a connection to your broker which you can start to use.
* Create an Amqp channel to send messages through.  By calling `$conn->getChannel()` without an integer parameter, the connection sets up a new Channel by sending commands to the RabbitMQ server.  Once this step has completed, you're ready to send (or receive) messages.
* Create an Amqp message.  One of the key components of the AMQPHP API is the `\amqp_091\wire\Method` class - this is used to represent ALL communications (incoming or outgoing) with the remote broker.  Methods are said to be either in read or write mode - in read mode, Method objects are created by reading an encoded message received from the broker

## API Outline
The current AMQPHP API is geared up towards "simple" consumers and producers, and is designed to be as simple and procedural as possible.  For a quick overview of the API, check the generated [UML class Diagram](https://github.com/BraveSirRobin/amqphp/raw/master/diag/amqp.png).  This API can be considered "relatively stable", although I'm not at a 1.0 release yet I don't see any reason to change too much, in particular I don't expect to change the *external* API at all.  One idea I have for a future extension is to write an "event machine" type package which could be used to write permanently connected Consumers, I think this is how Python/Twisted and Ruby Event machine work.

### 
