# Session Management

## Lifecycle

The Proxy is session based.  A session is a client connection.  It exists from the time a client connects until the client disconnects (or is disconnected by a fatal error).  A session is represented by a:
* **Client Session:** that is connected from the client host to the Proxy
* 2 **Server Sessions:** connected from the Proxy to a database instance.  They are:
    * A **Primary Session** is connected to the primary database instance
    * A **Replica Session** is connected with a Springtail replica node; however if no replica nodes are available there may just be a single Primary Session present.  

When a session is closed by the client, the associated Server Sessions are returned to a session pool indexed by the user and the database.  These are re-used when possible if the same user connects to the same database.  A pool may expire a session after a period of time.

In summary:
1.  A client connects to the proxy, a new client session is created.
2. The client session authenticates the user with the Primary database.
3. A query is received from the client
4. The query is parsed, if the query is a **read-only** query, a replica server is selected as follows:
    * Either a pooled server session is selected or,
    * A server session is created, and the user is authenticated
5. This continues until the client disconnects or a fatal error occurs that disconnects the session

