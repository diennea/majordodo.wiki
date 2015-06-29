# Slots

Sometime you need to exeute only one 'kind' of tasks, which can be for example some sort of 'critical section'. In this case you are going to use 'slots'.
A slow is like a  shared resource which can be accessed only by one task at a time. When a cclinet submits a task and requests to assign it to a 'slow' then the broker will reject the request to the client if there is another tasks in waiting or running status for that slot.

By means of this simple algorithm it is possibile to implement simple distributed locks whtout the need of expensive distributed lock algoritms. 
Assigning a task to the slow is like using the 'Lock.tryAcquire' methods of Java Concurrent Locks facility.