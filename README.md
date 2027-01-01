# Assesment areas

![interview-rubric](img/interview-rubric.png)

# Delivery framework

![delivery-framework](img/delivery-framework.png)

1. Requirements (Features) (˜5 mins)
   - Functional (`User` should be able to..)
   - Non-functional (`System` should be.. `..ities`, CAP, Latency, Scalable, Reliable)
     - Quantify also: e.g. latecy should be less than 100ms v/s low latency.

2. Core Entities (˜2 mins)
   - These are the core entities that your API will exchange and that your system will persist in a Data Model.
   - Who are the actors in the system? Are they overlapping? What are the nouns or resources necessary to satisfy the functional requirements?

3. API or System interface (˜5 mins)
   - Usually, this maps directly to the functional requirements we've already identified (but not always!). i.e. usually one API for each
     core func requirement.
   - API Protocol choices (always default to REST unless there's a usecase for the other.)
     - REST
     - GraphQL: Allows clients to specify exactly what data they want to receive, avoiding over-fetching and under-fetching. Choose this when you have diverse clients with different data needs.
     - RPC: Action-oriented protocol (like gRPC) that's faster than REST for service-to-service communication. Use for internal APIs when performance is critical.

4. (Optional) Data Flow (˜5 mins)
   - Define high level sequence of action in the system. You'll need it when you need it.

5. High level design (10-15 mins)
   - Primary goal is to design an architecture that satisfies the API we've designed in the prev steps, and thus, the requirements we've identified.
   - Start with simple/straight forward design for each component that satisfies the APIs, even if they seem naive. Complexity can then be layered and will naturally come as we start satisfying the non functional requirements, and can be elaborately tackled in the deep dive section of the interview.

6. Deep dive (˜10 mins)
   - Mainly to satisfy the non-fuctional reqs (`..ities`) we had noted down.

# Networking essentials

- Three important layers:
  1. Application layer (7): Protocols: DNS, HTTP, WebSockets, WebRTC etc.
     - REST: Default choice.
     - GraphQL: Solve over/under fetching problem. Get exactly the data needed, not less, not more. Use when flexibility of API responses is important.
     - gRPC: low latency S2S communication.
       ![http-rest-grpc](img/http-rest-grpc.png)
     - Server Sent Events (SSE): Realtime push communication. SSE is a nice hack on top of HTTP that allows a server to stream many messages, over time, in a single response from the server.
     - WebSockets: Real-time bidirectional communication.
     - WebRTC: Peer-to-peer communication. Useful when desingning collaborative applications like doc editors (however, other things like CRDTs are more widely used for doc editors instead of WebRTC), audio/video conferencing etc. Uses UDP! (all other's above are TCP based)
     - L7 loadbalancers, loadbalance per message, i.e. each message (even if on the same TCP connection), can route to
       a different backend client.
  2. Transport layer (4): E2E delivery. Reliability, flow control, etc. Protocols: TCP, UDP, QUIC
     - Keep TCP first choice - all guarantees but slow due to 3-way handshake.
     - UDP when - low latency, some data loss acceptable, high volume transfer, web browser support not needed etc.
       ![tcp-upd-comparision](img/tcp-udp.png)
     - L4 loadbalacing is per connection! i.e. the L4 loadbalances
       a connection to a backend client when it is established. Therefore, once established, all messages on the same connection go to the same client. Use L4 LBs for WebSockets.

  3. Network layer (3): Routing, packets etc. Protocols: IP

# On API Design

- ![api-choices](img/api-choices.png)
- API Choices:
  1.  REST
      - GET: Get a resource. Idempotent.
      - POST: Create a new resource. Not idempotent, multiple calls create multiple resources.
      - PUT: Replance a resource with the body, i.e. create if doesn't exist or update if exist. Idempotent.
      - PATCH: Updates part of an existing resource. Not guaranteed to be idempotent. Depends on implementation.
      - DELETE: Removes a resource. Idempotent.
  2.  GraphQL
  3.  RPC
- Pagination:
  1.  Offset based pagination: Simple. Client specifies how many records to skip and how many to return. e.g. /events?offset=20&limit=10. Not a great option when the list is updating in realtime, may lead to missed/duplicate records in response.
  2.  Cursor based pagination: Harder to implement, solves the problem of offset based pagination by using a pointer to a specific record instead of counting from the beginning. A cursor is returned in response, and the client passes the cursort to fetch next page.

# On Data Modeling

- Database choices:
  1.  Relational DB:
      - Keep default choice.
      - Use when strong consistency needed (ACID), scale.
      - Good for normalizing data (i.e. one data lives in one place, not duplicated at multiple places)
      - E.g. PostgreSQL, SQLite, etc.
  2.  Document DB:
      - Use when schema fast evolving, scale (high write throughput needed), deeply nested relations that would otherwise need a lot of joins in SQL.
      - Denormalized data (i.e. same data in multiple places)
      - E.g. MongoDB, CouchDB, etc.
  3.  Key-Value Store:
      - Good for high read-write usecases with simple key based read/write, that don't need complex queries.
      - E.g. Redis, DynamoDB
  4.  Wide-Column DB:
      - Organize data into column families where rows can have different sets of columns. They're optimized for massive write-heavy workloads and time-series data.
      - Works fast because they are essentially append only writes
      - Use for massive write volumes, time-series dta, analytics workloads
      - E.g. Cassandra, HBase, etc.
      - ![wide-column-db](img/wide-column-db.png)
  5.  Graph DB:
      - Stores data as nodes and edges, optimizing for traversing relationships b/w entities.
      - Almost never needed. So avoid. Even FB, Twitter, LinkedIn, etc model relationships using SQL DBs
      - E.g. Neo4j, Amazon Neptune, etc.
- Usual steps to follow:
  1. Determine the type of database you'll use
  2. List the columns needed to fulfill the functional requirements for each entity
  3. Specify primary and foreign keys for each relationship
  4. Determine which columns need indexes (if any)
  5. Determine whether you need to denormalize for performance
  6. Consider whether sharding is necessary. If yes, choose a shard key that matches your main access pattern.

# On DB Indexing

- Types of indexes:
  1. B-Tree Indexes:
     - Acheives fast search and update of data by maintaining a balanced tree
       structure that minimizes the number of disk reads needed to find any piece of data.
       ![b-tree](img/b-tree.png)
     - Has several advantages:
       - maintains sorted so range queries, ORDER BYs etc are fast.
       - self balances, so random inserts and deletes of rows don't degrade performance a lot.
       - handle both equality (email='x') and range searches (age > 25) equally well.
     - keep this default choice for interviews.
  2. LSM Tree (Log structured merge trees) Indexes:
     - Solve the problem of indexes for write heavy system. B-Tree indexes will become a performance bottleneck in such cases. LSM Trees are fundamentally for write heavy workloads (e.g. time seres database, logging system, analytics platforms etc) where you're constantly ingesting data but queries are less frequent or can tolerate some latency.
     - With B-trees, each index is its own separate structure that you can create on any column. LSM trees don't work this way. The LSM tree is the storage format for your entire table, sorted by the primary key.
     - Instead of updating data in place like B-trees, LSM trees use an append-only approach that's built for write-heavy workloads. LSM trees solve the write problem by batching writes in memory and flushing them to disk sequentially.
       ![lsm-tree](img/lsm-tree.png)
     - The disadvantage:
       - Although the write performance gains are huge, LSM tree indexes have degraded runtime performance becaue of the fact that at any time, the data can be at one of the 2-3 different places - Memtable, or Immutable memtable, or on the disk in SSTable. Therefore, worst case, a search might have to go through all these places before the record is found. Solves this problem by various techniques like - Bloom filters, Sparse Indexes, Compaction strategies.
  3. Hash Indexes
     - O(1) lookups.
       ![hash-index](img/hash-indexes.png)
     - The disadvantage:
       - Useless for range queries etc.
  4. Geospatial Indexes
     - Geohash
       - Simple and helps leverage the benifits of B-trees indexes for 2D data. The has preserves proximity of close/far locations.
         ![GeoHash](img/geohash.png)
     - Quadtrees
       - ![QuadTree](img/quadtree.png)
     - R-Tree
       - ![R-Tree](img/r-tree.png)
  5. Inverted Indexes
     - B-tree indexes can only help with prefix matches (like 'database%') or suffix matches (if you index the reversed content). When the pattern could match anywhere within the text, the database has no choice but to check every character of every post, reading entire text fields into memory to look for matches.
     - Inverted Indexes are best suited for full-text search usecases. Words are mapped to documents that contain those words.
     - The disadvantage:
       - Memory overhead to store the indexes
       - performance implication since the indexes need to be updated upon a change in the document.

- Index optimization patterns:
  - Composite index
    - Instead of creating multiple indexes (that even though is better than no index at all, still has
      the overhead of the database having to merge/intersect the results of the two indexes results), just
      create one index with both columns for e.g.
      ![composite-index](img/composite-index.png)
  - Covering index

- ![indexes-flowchart](img/indexes-flowchart.png)

# On Caching

- Serves data from memory instead of disk read, therefore super fast.
- Places where you'd typically put caches:
  - External caching (default choice in interview):
    - A distributed cache (Redis/Memcached, etc) typically shared by all app servers.
      ![external-cache](img/external-cache.png)
  - Content Delivery Network (CDN):
    - CDNs are geographically distributed network of servers that cache content closer to users.
      Instead of very request travelling to the origin server, a CDN stores copies of the content in
      the edge servers. e.g. Cloudflare, Akamai, etc.
      ![cdn.png](img/cdn.png)
    - Even though modern CDNs can cache API responses and dynamic content, in system design interviews the safest time to introduce a CDN is when your system serves static media at scale.
  - Client side caching:
    - Client-side caching stores data close to the requester to avoid unnecessary network calls. This usually means the user's device, like a browser (HTTP cache, localStorage) or mobile app using local memory or on-device storage. But it can also mean caching within a client library. For example, Redis clients cache cluster metadata like which nodes are in the cluster and which slots are assigned to them. That way, the client can route requests directly to the right node without querying the cluster on every operation.
    - This could be problematic in situations where we don't have control of the client, because the cache is completely on client side and it can go stale with no way to invalidate the cache or refresh it etc.
      ![client-caching](img/client-caching.png)
  - In-process caching:
    - Cache data within the app server process itself. Its even faster than distributed caches like Redis etc since it avoids Network calls too.
    - Fast but the obvious problem is that each server holds its own cache and there's no shared source of truth.
      ![in-process-cache](img/inprocess-cache.png)
    - Use in-process caching for small, frequently accessed values that rarely change. It is great for speed but not a replacement for Redis.
  - Cache Architectures:
    - Defines how we read and write to cache. This decision changes performance, consistency and complexity of the system:
      - Cache-Aside (Lazy loading) (Keep as default choice for interviews):
        - Check in cache, if present, return, otherwise fetch from db, store in cache and then return.
          ![cache-aside-pattern](img/cache-aside-pattern.png)
        - Cache-aside only caches data when needed, which keeps the cache lean. The downside is that a cache miss causes extra latency.
      - Write-Through Caching:
        - the application writes only to the cache. The cache then synchronously writes to the database before returning to the application. The write operation does not complete until both the cache and database are updated (this is important).
        - In general, doing this requires the caching implementation to support write through either out of the box or through some sdk/framework level support, i.e. the caching implementation _must_ succeed a write only when the data is written to the DB.
          ![write-through-cache](img/write-through-cache.png)
        - Tradeoff is slower write (coz cache+db both need to be written), cache pollution coz a lot of data that is never read back will also be written. System can also end up in incosistent state if write to cache succeeds but fails for DB, etc.
        - Use this architecture _only_ when reads _must_ always return fresh data and the system can tolerate slightly slower writes.
      - Write-Behind (Write-Back) Caching:
        - With write-behind caching, the application writes only to the cache. The cache batches and writes the data to the database asynchronously in the background.
          ![write-behind-cache.png](img/write-behind-cache.png)
        - This design makes writes extremely fast, however at a big risk of losing writes to DB if the cache fails before writing to DB. So this is good for usecases that need fast write and occasional data loss is acceptable e.g. metrics pipelines, analytics, etc.
      - Read-Through Caching:
        - The cache acts as a smart proxy. Your application never talks to the database directly. On a cache miss, the cache itself fetches from the database, stores the data, and returns it.
        - This is the read equivalent of write-through. In both patterns, the cache acts as an intermediary that handles database operations. Read-through manages reads, write-through manages writes.
          ![read-through-cache.png](img/read-through-cache.png)
        - This design centralizes caching logic but adds complexity just like write through cache and needs sdk/framework level support from the caching implementation. In practice, rarely used other than in specialized systems like CDN which do exactly this type of caching.

# On Contention

- Contention is when multiple DB transactions are wanting to read/update the same resource (think row)
- Solutions:
  - Single DB node:
    1. Pessimistic Locks (Think `FOR UPDATE`):
       a. Assumes that contentions/race will eventually happen, therefore acts in advance.
       b. Suited for high contention scenarios/write heavy systems.
       c. Has a performance implications.

    2. Isolation Levels - how do concurrent txns in a DB interact:
       a. `READ UNCOMMITTED` - Can see uncommitted changes from other transactions (rarely used)
       b. `READ COMMITTED` - Can only see committed changes (default in PostgreSQL)
       c. `REPEATABLE READ` - Same data read multiple times within a transaction stays consistent (default in MySQL)
       d. `SERIALIZABLE` - Strongest isolation, transactions appear to run one after another. Extremely detrimental to performance, especially for high contention scenarios.

    3. Optimistic Concurrency Control (Think `compare-and-swap` pattern):
       a. Optimistically assumes that contentions/race will be rare.
       b. Suited for low contention/read heavy systems.
       c. Low performance implication.

- Multiple DB nodes:
  - The problem gets significantly difficult here. Requires coordination between multiple nodes.
  1. Two-phase Commit (2PC):
     - Coordinatar and nodes. Coordinator issues Prepare and Commit commands.
     - Extremely flaky and under-performant.
     - However, provides strong consistency gurantees. Therefore, keep it as a last resort, but when you need it, then you need it!

  2. Distributed locks (Think `Redis TTL`, `Zookeeeper/etcd`):
     - Top choice when you need application level distributed locking for better UX. Think seat reservation for a small window of time.

![contention-pattern](img/contention-pattern.png)

# On Scaling Reads

- When a need to scale read arises, follow this (in order):
  - Optimize read performance within your DB (index & denormalization)
  - Scale your DB horizontally (read replicas and/or sharding)
  - Add external caching layers (application and/or CDN)

# On Redis (In-memory datastructure store)

## Popular Usecases

- Cache
- Distributed locks
- Rate limiter
- Stream
- Heap
- Geospatial Indexes
- Pub/Sub
