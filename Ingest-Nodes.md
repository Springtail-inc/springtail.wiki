The ingest nodes are responsible for synchronizing the replica data with the primary database data.  There are two different key states of operation -- `INITIALIZE` and `RUNNING`.

# Initialization

When the system is started in the `INITIALIZE` state, the ingest node performs the following actions:

1. Connect to the logical replication slot and begin capturing the stream of mutations.
1. Capture the set of tables to synchronize and [copy them](TableCopy) to the replica storage.
1. Play forward any in-flight changes since the table snapshots were captured to ensure we have a consistent snapshot of the entire system.
1. Move into the RUNNING state.

# Running

When the system is started in the `RUNNING` state, the ingest node performs the following actions:

1. Connect to the logical replication slot and begin capturing the stream of mutations.
1. Perform any [recovery](Recovery) required to bring the system to a consistent snapshot.
1. Play forward any changes recorded into the local log since recovery began.
1. Move into a steady-state operation.

# Steady-state operation

During steady-state operation the system is capturing changes from the logical replication stream and applying them to it's local copy of the data.  The majority of changes are DML statements that mutate the table data.  The system also handles DDL statements, either directly or via a table copy depending on the kind of change involved.

## Logical replication stream handling

The ingest node is composed of three pipelined components -- the `writer`, the `reader`, and the `committer`.  These three components also interact with the `copy-table` and `write-cache` components to handle DDL statements and fast-forward operations respectively.

### The `writer`

The writer is responsible for capturing the logical replication stream from the primary database and streaming it to local storage.  Once the data is written to local storage Springtail can acknowledge received data, ensuring that the primary WAL won't fill up causing us to lose the replica slot.  Writes to local storage are handled asynchronously -- messages from the replica stream are concurrently passed to the `reader` for processing.

### The `reader`

The reader is responsible for capturing per-table data mutations into batches that can then be applied against the table data.  **Talk about batches, interaction with copy-table and write-cache, passing batches to the committer.**

## The `committer`