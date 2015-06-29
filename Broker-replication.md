Broker Replication

Broker can run in replication mode, that is that there are multiple JVM processes which could act a broker.

Only a JVM is the "leader broker", the others will be defined a "followers".

Leadership is obtained using ZooKeeper, when a broker acquires leadership it is given a "fencing token", which is the current ZK transaction ID of the creation of the ephemeral node (TODO.......)

Replication uses BooKeeper  in order to replicate status beetween brokers.

Leader Broker writes data on a BK ledger and followers reads continuosly from the same ledgers. Information on the actual ledgers is saved on ZK, see https://github.com/ivankelly/bookkeeper-tutorial

 

Checkpoints

Brokers do not share any other resource expect from bookkeeer ledgers, in order to be able to delete old ledgers a local checkpoint strategy is needed.

There is a configurable interval of time between checkpoints.

When it is time to create a checkpoint a dump of the broker status if saved to the local file system (directory "snapshot"), each napshot file will contain:

    a dump of each task status
    a dump of each node status
    the sequence number (ledgerid + seqnumber) of the last written (o read) entry to the log stream
    a timestamp (for debug purposes only)

Upon start there are three cases:

    no broker ever registered itself on ZK (o this is the only broker ever registered), no ledger exists -> start a brand new system and start the operations as a leader
    broker starts up as a leader, recover the last snapshot and every ledger (reading only entries after the checkpoint sequence number) and start the operations as a leader
    broker starts up as a follower and at least a snapshot exists recover the last snapshot and every ledger (reading only entries after the checkpoint sequence number) and start following the log stream
    broker starts up as a follower and no snapshot exists, then download a snapshot file from the actual leader and  recover the last snapshot and every ledger (reading only entries after the checkpoint sequence number) and start following the log stream

bad special case: we are in a clustered setup, we are the leader, no snapshot exists, no ledgers exists.....?start a new system ?

other special case: starting as a follower, latest snapshot is out-to-date....we need do download the lastest snapshot from the leader

Checkpoints and ledgers a deleted after a given period of time, it will be a tunable configuration parameter, the admin must be sure that every broker keep in synch with the log stream