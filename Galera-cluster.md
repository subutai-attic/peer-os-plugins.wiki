### Introduction
Galera Replication is a synchronous multi-master replication plug-in for InnoDB. It is very different from the regular MySQL Replication, and addresses a number of issues including write conflicts when writing on multiple masters, replication lag and slaves being out of sync with the master. Users do not have to know which server they can write to (the master) and which servers they can read from (the slaves).

### Galera Replication has a number of benefits:

* A high availability solution with synchronous replication, failover and resynchronization
* No loss of data
* All servers have up-to-date data (no slave lag)
* Read scalability
* 'Pretty good' write scalability
* High availability across data centers
