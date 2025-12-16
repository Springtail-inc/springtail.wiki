# Redis

Springtail has two main purposes for Redis. First is to store configuration in it and second, as an IPC mechanism for sharing the states between server processes and queuing DDL updates that need to be processed. All storage keys in Redis are prefixed with the database instance id that the data structure belongs to.

## Redis configuration database

The configuration database has the following data structures:

1. **&lt;instance id&gt;:instance_state** -- this is a hash table that has Postgres database id as a key and Springtail state of that database as a value. During normal operation the state of the database is set to `running`. When a new database is first introduced for replication, its state will be set to `initialize`.
2. **&lt;instance id&gt;:db_config** -- this is a hash table that has Postgres database id a a key and Springtail configuration data for this database as a value. Here are the data stored per database:
```
{
   "name": "<database name>",
   "replication_slot": "<replication slot name>",
   "publication_name": "<publication name>",
   "include": {
       "schemas": [<list of replicated schemas or "*">]
   }
}
```
3. **&lt;instance id&gt;:fdw** -- this is a hash table that has an FDW id as a key and an FDW configuration as a value. Here are the data stored in this hash table per FDW:
```
{
    "db_prefix": "<database name prefix>",
    "fdw_user": "<name of FDW user>",
    "host": "<host name>",
    "password": "<user password>",
    "port": <database port>,
    "proxy_password": "<proxy password>",
    "state": "<FDW state>",
    "sync_seconds": <sync time>
}
```
* During normal operation the state of FDW will be set to `running`.

4. **&lt;instance id&gt;:instance_config** -- this is a hash table that has 
5. **&lt;instance id&gt;:fdw_ids**
6. **&lt;instance id&gt;:fdw_dbs**
7. **&lt;instance id&gt;:admin_console**
8. **&lt;instance id&gt;:coordinator_state**

## Redis data database
