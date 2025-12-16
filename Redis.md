# Redis

Springtail has two main purposes for Redis. First is to store configuration in it and second, as an IPC mechanism for sharing the states between server processes and queuing DDL updates that need to be processed. All storage keys in Redis are prefixed with the database instance id that the data structure belongs to.

## Redis configuration database

The configuration database has the following data structures:

1. **&lt;instance id&gt;:instance_state** -- this is a hash table that has Postgres database id as a key and Springtail state of that database as a value. During normal operation the state of the database is set to `running`.
2. **&lt;instance id&lt;:db_config**
3. **&lt;instance id&lt;:fdw**
4. **&lt;instance id&lt;:instance_config**
5. **&lt;instance id&lt;:fdw_ids**
6. **&lt;instance id&lt;:fdw_dbs**
7. **&lt;instance id&lt;:admin_console**
8. **&lt;instance id&lt;:coordinator_state**

## Redis data database
