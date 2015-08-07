# Embedded Mode

You can running brokers and workers inside other JVMs (this is actually the most frequent setup of Majordodo).

In order to run embbeded brokers and workers you can start using the majordodo-embeeded project.

Embeddable artifacts are the most common way to develop unit tests.

When running in embedded mode there is a special in-JVM client which implements the same API of the HTTP-based client but it talks to the broker without using the network.

Embedded workers usually will talk to the (single) embedded broker using in-JVM comunication, so unit tests will not use the network at all.