# Chapter 2 - Sending messages.

Amqp applications that send  messages are called "producers", although
a single application can both produce and consume messages at the same
time.  Producing means sending a message to the broker, there are ways
of getting the broker to respond either in cases where a message fails
or  cannot  be  immediately  delivered, or  by  acknowledging  message
receipt.