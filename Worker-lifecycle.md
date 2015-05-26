Worker Node Connection Management

Each worker node connects to the actual leader broker with a single TCP connection over which are multiplexed deliveries of messages.

If the TCP connections goes goes for any reason the node must look for a new leader broker and retry the connection.

When a node boots it created an unique id ("process id").

From the broker point of view if a node does not reconnect within a configurable amount of time it is considered dead, and the actual worker node id cannot be used any more.

When the broker sends messages to the worker node it sends the current "fencing token" (and id assigned from ZK when the broker is elected as a leader), which prevents the worker node from talking with a "stale leader" (if a broker receives a message from a node which tells that the fencing token is no more valid, because the node is listening on ZK)  then the JVM of the broker is halted imediately (like System.exit)

When a worker sends messages to the broker is sends the current "process id", which prevents the broker from taking with a "dead node", if the node receives a message from the broker which tell the the "process id" is dead then the JVM of the node is halted imediately (like System.exit)
Status of a Node

    CONNECTED: a valid TCP connection is active
    DISCONNECTED: no TCP connection is active, but there are tasks assigned to the node
    DEAD: no connection is present for a long time
    SHUTDOWN: the node gracefully shutdown

When a Node transistions from the DISCONNECTED to the DEAD status then recovery is scheduled for each task present on the node (based on the retry_policy of the task)