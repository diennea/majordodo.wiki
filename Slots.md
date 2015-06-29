# Slots

Sometime you need to exeute only one 'kind' of tasks, which can be for example some sort of 'critical section'. In this case you are going to use 'slots'.

A **slot** is like a  shared lock which can be acquired by one task at a time. When a client submits a task and requests to assign it to a 'slot' then the broker will reject the request if there is another tasks in waiting or running status for that slot.

By means of this simple algorithm it is possibile to implement simple distributed locks whitout the need of expensive distributed lock algoritms. 
Assigning a task to the slot is like using the 'Lock.tryAcquire' methods of Java Concurrent Locks facility.