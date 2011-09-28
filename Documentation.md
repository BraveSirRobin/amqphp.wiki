# AMQPHP User Documentation

## Introduction

AMQPHP is  an Amqp implementation written  in pure PHP  (the clue's in
the  name!).   AMQPHP  is  written  using namespaces  (PHP  5.3+)  and
features an Phing/XSLT based  code generation system.  Using code generation
means that  AMQPHP can more  easily keep up  with changes in  the Amqp
0.9.1 protocol, for example  exchange to exchange bindings in RabbitMQ
can be supported without re-writing  any PHP code.  AMQPHP can be used
to  write both Amqp  producers and  consumers, and  can use  SSL, with
client certificates and peer-verification.


## Getting Started.

Amqphp  must   be  built   using  the  standard   PHP  build   tool  -
[Phing.](http://phing.info/) If you don't  want to use Phing, download
one of the tagged releases from Github, these always include pre-built
sources.  There are 2 varieties of  build - *CPF* i.e. Class Per File,
and *NSPF*  i.e. Namespace per  file.  Use the  former if you  need to
autoload classes, use the latter if you don't.


## User Manual

This manual  covers all  aspects of using  the **Amqphp** API,  but it
does  not cover and  broker architecture,  configuration or  any other
general Amqp  topics.  There  are many places  on the web  which cover
this    material,    I'd     recommend    the    [RabbitMQ    concepts
tutorial](http://www.rabbitmq.com/tutorials/amqp-concepts.html)  as  a
good place to start.

1. [Amqp concepts](Concepts)
2. [API Overview](Api)
3. [Sending messages](Sending)
4. [A simple message reader](Receiving)
5. [Consuming messages](Consuming)
6. [RabbitMQ extensions](RabbitExtensions)
7. [Persistent connections](PConnections)

