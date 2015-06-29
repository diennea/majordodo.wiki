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
    

Upon start a broker is a "follwer" and recovvers from snapshots directory and BK ledgers. Then it starts leader election. While in "follower" mode the broker tail the log and applies cchanges to its own copy of the view of the system. When a broker is elected as the leader than it opens the actual ledger (this operation will fence any other zombie broker...) and begins to acccept incamin requests from clients and from workers.

bad special case: we are in a clustered setup, we are the leader, no snapshot exists, no ledgers exists.....?start a new system ?

other special case: starting as a follower, latest snapshot is out-to-date....we need do download the lastest snapshot from the leader

Checkpoints and ledgers a deleted after a given period of time, it will be a tunable configuration parameter, the admin must be sure that every broker keep in synch with the log stream