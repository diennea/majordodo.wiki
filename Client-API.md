# Client API

Majordodo main client API is HTTP/JSON based. Operations are:

* submit a single task
* submit multiple task
* begin a transaction
* commit a transaction
* rollback a transaction
* get tasks status

For Java client it is better to use the official Java Client API, which is based on Apache Commons HttpComponents and Jackson Mapper (for JSON). It provides connection pooling and it is mantainer from Majorodo dev team.

**Transactions**

Submission of tasks can be done inside the context of a transaction. Only when the transaction gets committed then actually the tasks are scheduled for execution. Upon rollback tasks are discarded automatically.
Given the stateless nature of Http (even when using persistent/keep-alive connections) abandoned (uncommitted) transaction are automatically rolledback after a configurable period of inactivity

**Slots**

If a task is submitten within a slot then response of the submitTask (and submitTasks) request will not return a new taskid if the slot is already busy.
When running inside a transaction the slot is locked immediately, and it is freed automatically on rollbacks