Broker Replication

Broker can run in replication mode, that is that there are multiple JVM processes which could act a broker.

Only a JVM is the "leader broker", the others will be defined a "followers".

Leadership is obtained using ZooKeeper with a "simple" master election algorithm,

Replication uses BooKeeper  in order to replicate status beetween brokers.

Leader Broker writes data on a BK ledger and followers reads continuosly from the same ledgers. Information on the actual ledgers is saved on ZK, see https://github.com/ivankelly/bookkeeper-tutorial


Checkpoints

Brokers do not share any other resource expect from BK ledgers and ZK filesystem, in order to be able to delete old ledgers a local checkpoint strategy is needed.

There is a configurable interval of time between checkpoints.

When it is time to create a checkpoint a dump of the broker status if saved to the local file system (directory "snapshot"), each snapshot file will contain:

    a dump of the status of every task
    a dump of the status of every worker
the sequence number (ledgerid + seqnumber) of the last entry of the log stream applied to the in memory status at the time of the snapshot
    

Upon start a broker is a "follower" and recovers from snapshots directory and BK ledgers. Then it starts leader election. While in "follower" mode the broker "tails" the log and applies changes to its own copy of the view of the system. When a broker is elected as the leader than it opens the actual ledger (this operation will fence any other zombie broker...) and it begins to accept incoming  requests from clients and from workers.

when a new broker joins the cluster it looks on ZK for ledgers, and if the whole set of ledgers is still on BK  than it replays the whole logs, if not than it connects to the actual leader broker, downloads a snapshot and recovers from it

