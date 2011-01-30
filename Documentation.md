# AMQPHP User Documentation

## Introduction
AMQPHP is an Amqp implementation written in pure PHP (the clue's in the name!).  AMQPHP is written using namespaces (PHP 5.3+) and features an XSLT based code generation system.  Using code generation means that AMQPHP can more easily keep up with changes in the Amqp 0.9.1 protocol, for example exchange to exchange bindings in RabbitMQ can be supported without re-writing any PHP code.  AMQPHP can be used to write both Amqp producers and consumers, and can use SSL, with client certificates and peer-verification.