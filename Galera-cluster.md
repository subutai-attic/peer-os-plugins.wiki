### Introduction
Galera Replication is a synchronous multi-master replication plug-in for InnoDB. It is very different from the regular MySQL Replication, and addresses a number of issues including write conflicts when writing on multiple masters, replication lag and slaves being out of sync with the master. Users do not have to know which server they can write to (the master) and which servers they can read from (the slaves).

### Galera Replication has a number of benefits:

* A high availability solution with synchronous replication, failover and resynchronization
* No loss of data
* All servers have up-to-date data (no slave lag)
* Read scalability
* 'Pretty good' write scalability
* High availability across data centers

### Prerequisites
Minimum:
* **3 nodes** in environment
* **1GB of RAM.** Provisioning enough memory for your data set is essential to prevent performance degradation and crashes. Memory usage for clusters is difficult to predict so be sure to allow plenty.
* **1GHz single core CPU**
* **100 Mbps network connectivity**

### Working with cluster
Enter the MySQL shell: 

default password: **root**
```
root@Container1:/# mysql -u root -p
Enter password: 
Welcome to the MariaDB monitor.  Commands end with ; or \g.
Your MariaDB connection id is 69
Server version: 10.1.19-MariaDB-1~trusty mariadb.org binary distribution

Copyright (c) 2000, 2016, Oracle, MariaDB Corporation Ab and others.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

MariaDB [(none)]>
```
Check the MySQL and wsrep version:
```
MariaDB [(none)]> SHOW STATUS LIKE 'wsrep%';
+------------------------------+--------------------------------------+
| Variable_name                | Value                                |
+------------------------------+--------------------------------------+
| wsrep_apply_oooe             | 0.000000                             |
| wsrep_apply_oool             | 0.000000                             |
| wsrep_apply_window           | 0.000000                             |
| wsrep_causal_reads           | 0                                    |
| wsrep_cert_deps_distance     | 0.000000                             |
| wsrep_cert_index_size        | 0                                    |
| wsrep_cert_interval          | 0.000000                             |
| wsrep_cluster_conf_id        | 3                                    |
| wsrep_cluster_size           | 3                                    |
| wsrep_cluster_state_uuid     | 7fd824ae-d684-11e6-8db5-3f2be68bde20 |
| wsrep_cluster_status         | Primary                              |
| wsrep_commit_oooe            | 0.000000                             |
| wsrep_commit_oool            | 0.000000                             |
| wsrep_commit_window          | 0.000000                             |
| wsrep_connected              | ON                                   |
| wsrep_desync_count           | 0                                    |
| wsrep_evs_delayed            |                                      |
| wsrep_evs_evict_list         |                                      |
| wsrep_evs_repl_latency       | 0/0/0/0/0                            |
| wsrep_evs_state              | OPERATIONAL                          |
| wsrep_flow_control_paused    | 0.000000                             |
| wsrep_flow_control_paused_ns | 0                                    |
| wsrep_flow_control_recv      | 0                                    |
| wsrep_flow_control_sent      | 0                                    |
| wsrep_gcomm_uuid             | 835ffea5-d684-11e6-9589-3bc2c9331777 |
| wsrep_incoming_addresses     | ,,                                   |
| wsrep_last_committed         | 0                                    |
| wsrep_local_bf_aborts        | 0                                    |
| wsrep_local_cached_downto    | 18446744073709551615                 |
| wsrep_local_cert_failures    | 0                                    |
| wsrep_local_commits          | 0                                    |
| wsrep_local_index            | 1                                    |
| wsrep_local_recv_queue       | 0                                    |
| wsrep_local_recv_queue_avg   | 0.000000                             |
| wsrep_local_recv_queue_max   | 1                                    |
| wsrep_local_recv_queue_min   | 0                                    |
| wsrep_local_replays          | 0                                    |
| wsrep_local_send_queue       | 0                                    |
| wsrep_local_send_queue_avg   | 0.000000                             |
| wsrep_local_send_queue_max   | 1                                    |
| wsrep_local_send_queue_min   | 0                                    |
| wsrep_local_state            | 4                                    |
| wsrep_local_state_comment    | Synced                               |
| wsrep_local_state_uuid       | 7fd824ae-d684-11e6-8db5-3f2be68bde20 |
| wsrep_protocol_version       | 7                                    |
| wsrep_provider_name          | Galera                               |
| wsrep_provider_vendor        | Codership Oy <info@codership.com>    |
| wsrep_provider_version       | 25.3.18(r3632)                       |
| wsrep_ready                  | ON                                   |
| wsrep_received               | 4                                    |
| wsrep_received_bytes         | 429                                  |
| wsrep_repl_data_bytes        | 0                                    |
| wsrep_repl_keys              | 0                                    |
| wsrep_repl_keys_bytes        | 0                                    |
| wsrep_repl_other_bytes       | 0                                    |
| wsrep_replicated             | 0                                    |
| wsrep_replicated_bytes       | 0                                    |
| wsrep_thread_count           | 2                                    |
+------------------------------+--------------------------------------+
58 rows in set (0.00 sec)
```
The most important value is:

    | wsrep_ready                  | ON                                   |
If wsrep_ready is ON, it works! You also have to check the wsrep_cluster_size parameter. If wsrep_ready is ON and wsrep_cluster_size is egual to number of the nodes, then your cluster is properly working.

To get cluster size execute this command:
```
MariaDB [(none)]> SHOW STATUS LIKE 'wsrep_cluster_size' ;
+--------------------+-------+
| Variable_name      | Value |
+--------------------+-------+
| wsrep_cluster_size | 3     |
+--------------------+-------+
1 row in set (0.00 sec)
```
### Manage cluster:

For managing cluster from plugin, user should go to *Manage* tab. From there you check out nodes statuses, start and stop them.
Also if you want manually manage nodes, need execute below commands in particular container:

Start node:
```
service mysql start
```
Stop node:
```
service mysql stop
```
Status node:
```
service mysql status
```

Add node:

You can easily add node. Plugin will reconfigure cluster for you:
[[images/galera2.png]]

Delete node:

Need click one button and confirm your action:
[[images/galera.png]]