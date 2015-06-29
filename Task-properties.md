## Task properties
- taskid: unique id of the task (java 64bit signed long)
- submissionts: timestamp of the submission of the task to the broker
- lastmodifiedts: timestamp of the last modifiation of the status of the task
-  userid: id of the user who owns the task
- status: task status (see lifecycle)
- deadline: deadline timestamp, after this timestamp the task wil not be executed anymore
- maxattempts: maximum number of execution attempt, 1 = execute at-most-once, 0=execute at least once (retry forever), other values...
- attempts: number of actual attempts
- executor: id of the last worker which was assigned to the task
- slot: see docs about 'slots'

## Task life cycle

This is the lifecycle of a Task

- "waiting": Task is waiting for a worker  
- "running": Task is running on one executor node   
- "error": Task execution resulted in an error 

Every task stats from the "waiting" status, possible transitions are:
   - waiting -> running
   - waiting -> error
   - running -> error
 
Errors are of two types:
- exception during the execution
- crash of the worker which is executing the task

Upon and error the task usuallly gets re-scheduled, eventually checking for 'deadline' and 'maxattempts' 
