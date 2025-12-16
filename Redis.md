# Redis

Springtail has two main purposes for Redis. First is to store configuration in it and second, as an IPC mechanism for sharing the states between server processes and queuing DDL updates that need to be processed. All storage keys in Redis are prefixed with the database instance id that the data structure belongs to.

## Redis configuration database

The configuration database has the following data structures:

1. **&lt;instance id&gt;:instance_state**
2. **<instance id>:db_config**
3. **<instance id>:fdw**
4. **<instance id>:instance_config**
5. **<instance id>:fdw_ids**
6. **<instance id>:fdw_dbs**
7. **<instance id>:admin_console**
8. **<instance id>:coordinator_state**

## Redis data database
