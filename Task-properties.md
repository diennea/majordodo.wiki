## Task properties:
- taskid: unique id of the task (java 64bit signed long)
- submissionts: timestamp of the submission of the task to the broker
- lastmodifiedts: timestamp of the last modifiation of the status of the task
-  userid: id of the user who owns the task
- status: task status (see lifecycle)
- expirets: expire timestamp
- maxattempts: maximum number of execution attempt, 1 = execute at-most-once, 0=execute at least once (retry forever), other values...
- attempts: number of actual attempts
- executor: id of the last worker which was assigned to the task

## Task life cycle

This is the lifecycle of a Task

- "waiting": Task never run  
- "running": Task is running on one executor node   
- "failed": Task execution resulted in an unhandled error (usually an uncatched exception)   
- "cancelled": Task never run, expired (or manually   
- "needs_recovery":The worker which was executing the task crashed, task is waiting for recovery

 Every task stats from the "waiting" status, possible transitions are:
   - waiting -> running
   - waiting -> cancelled
   - running -> failed
   - running -> needs_recovery
   - needs_recovery -> running
   - needs_recovery -> cancelled      
