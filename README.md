# System Design Interview Prep

## Table of Contents

- [Assessment Areas](#assessment-areas)
- [Delivery Framework](#delivery-framework)
- [Networking Essentials](#networking-essentials)
- [API Design](#api-design)
- [Data Modeling](#data-modeling)
- [DB Indexing](#db-indexing)
- [Caching](#caching)
- [Contention](#contention)
- [Scaling Reads](#scaling-reads)
- [Redis](#redis)

## Assessment Areas

![System design interview assessment rubric](img/interview-rubric.png)

## Delivery Framework

![Interview delivery framework and time breakdown](img/delivery-framework.png)

1. **Requirements (features)** (~5 mins)
   - **Functional:** "The user should be able to..."
   - **Non-functional:** "The system should be..." Think _-ities_, CAP, latency, scalability, reliability.
     - Quantify these too. For example, "latency should be less than 100 ms" instead of "low latency."

2. **Core entities** (~2 mins)
   - These are the core entities that your API will exchange and that your system will persist in a data model.
   - Who are the actors in the system? Are they overlapping? What are the nouns or resources necessary to satisfy the functional requirements?

3. **API or system interface** (~5 mins)
   - Usually, this maps directly to the functional requirements we've already identified (but not always!). Think one API for each core functional requirement.
   - **API choices:**
     - **REST:** Default to this unless there's a use case for another option.
     - **GraphQL:** Allows clients to specify exactly what data they want to receive, avoiding over-fetching and under-fetching. Choose this when you have diverse clients with different data needs.
     - **RPC:** Action-oriented approach (like gRPC) that can be faster than REST for service-to-service communication. Use for internal APIs when performance is critical.

4. **Data flow** (optional, ~5 mins)
   - Define the high-level sequence of actions in the system. You'll need it when you need it.

5. **High-level design** (10-15 mins)
   - The primary goal is to design an architecture that satisfies the API we've designed in the previous steps and thus the requirements we've identified.
   - Start with a simple design for each component that satisfies the APIs, even if it seems naive. Complexity will come naturally as we start satisfying the non-functional requirements. Tackle it in the deep dive.

6. **Deep dive** (~10 mins)
   - Mainly to satisfy the non-functional requirements (the _-ities_) we noted down.

## Networking Essentials

Three important layers:

### Application Layer (L7)

**Protocols:** DNS, HTTP, WebSockets, WebRTC, etc.

- **REST:** Default choice.
- **GraphQL:** Solves the over-fetching/under-fetching problem. Get exactly the data needed, not less, not more. Use when flexibility of API responses is important.
- **gRPC:** Low-latency service-to-service communication.

![HTTP, REST, and gRPC comparison](img/http-rest-grpc.png)

- **Server-Sent Events (SSE):** Real-time push communication. SSE is a nice hack on top of HTTP that allows a server to stream many messages over time in a single response.
- **WebSockets:** Real-time bidirectional communication.
- **WebRTC:** Peer-to-peer communication. Useful for collaborative applications like doc editors and audio/video conferencing. For doc editors, think about CRDTs for handling concurrent edits too. WebRTC typically uses UDP, unlike the TCP-based setups above.

**L7 load balancing is per message.** Even on the same TCP connection, each request can be routed to a different backend server.

### Transport Layer (L4)

End-to-end delivery, reliability, flow control, etc. **Protocols:** TCP, UDP, QUIC.

- **TCP:** Keep this as the first choice for reliable, ordered delivery. The three-way handshake adds latency.
- **UDP:** Think low latency, some data loss acceptable, high-volume transfer, no need for direct browser support, etc.

![TCP and UDP comparison](img/tcp-udp.png)

**L4 load balancing is per connection!** The load balancer picks a backend server when the connection is established. All messages on that connection go to the same server. Use L4 load balancers for WebSockets.

### Network Layer (L3)

Routing, packets, etc. **Protocol:** IP.

## API Design

### API Choices

![Choosing between REST, GraphQL, and RPC](img/api-choices.png)

- **REST**
  - `GET`: Get a resource. Idempotent.
  - `POST`: Create a new resource. Not idempotent by default; multiple calls can create multiple resources.
  - `PUT`: Replace a resource with the request body. Create it if it doesn't exist or update it if it does. Idempotent.
  - `PATCH`: Update part of an existing resource. Not guaranteed to be idempotent. Depends on the implementation.
  - `DELETE`: Remove a resource. Idempotent.
- **GraphQL**
- **RPC**

### Pagination

- **Offset-based pagination:** Simple. The client specifies how many records to skip and how many to return, e.g. `/events?offset=20&limit=10`. Not a great option when the list is updating in real time. You may miss records or see duplicates.
- **Cursor-based pagination:** Harder to implement. Instead of counting from the beginning, use a pointer to a specific record. The response includes a cursor, and the client passes it to fetch the next page.

## Data Modeling

### Database Choices

#### Relational DB

**Default choice.**

- Use when you need strong consistency (ACID) and scale.
- Good for normalizing data (i.e. each piece of data lives in one place instead of being duplicated).
- **Examples:** PostgreSQL, SQLite.

#### Document DB

- Use when the schema is evolving fast, you need high write throughput, or you have deeply nested relationships that would otherwise need a lot of joins in SQL.
- Denormalized data (i.e. the same data in multiple places).
- **Examples:** MongoDB, CouchDB.

#### Key-Value Store

- Good for high read/write volumes with simple key-based access that doesn't need complex queries.
- **Examples:** Redis, DynamoDB.

#### Wide-Column DB

- Organizes data into column families where rows can have different sets of columns.
- Writes are fast because they're essentially append-only.
- **Use for:** Massive write volumes, time-series data, analytics workloads.
- **Examples:** Cassandra, HBase.

![How a wide-column database organizes rows and column families](img/wide-column-db.png)

#### Graph DB

- Stores data as nodes and edges, optimizing for traversing relationships between entities.
- **Interview reminder:** Almost never needed, so avoid it. Even Facebook, Twitter, and LinkedIn model relationships using SQL databases.
- **Examples:** Neo4j, Amazon Neptune.

### Data Modeling Steps

1. Determine the type of database you'll use.
2. List the columns needed to fulfill the functional requirements for each entity.
3. Specify primary and foreign keys for each relationship.
4. Determine which columns need indexes (if any).
5. Determine whether you need to denormalize for performance.
6. Consider whether sharding is necessary. If yes, choose a shard key that matches your main access pattern.

## DB Indexing

### Types of Indexes

#### B-Tree Indexes

**Default choice for interviews.** A balanced tree minimizes the number of disk reads needed to find any piece of data, making searches and updates fast.

![B-tree index structure](img/b-tree.png)

**Advantages:**

- Keeps data sorted, so range queries and `ORDER BY` are fast.
- Self-balances, so random inserts and deletes don't degrade performance much.
- Handles both equality (`email = 'x'`) and range searches (`age > 25`) well.

#### LSM Trees (Log-Structured Merge Trees)

**Use for write-heavy workloads** where B-tree indexes can become a bottleneck. Think time-series databases, logging systems, analytics platforms, etc. You're constantly ingesting data, but queries are less frequent or can tolerate some latency.

With B-trees, each index is its own separate structure that you can create on a column. In an LSM-based store, the LSM tree can be the storage format for your entire table, sorted by the primary key.

Instead of updating data in place like B-trees, LSM trees use an append-only approach. They batch writes in memory and flush them to disk sequentially.

![LSM tree write path from memory to disk](img/lsm-tree.png)

**Trade-off:** Faster writes can mean slower reads. The data might be in the memtable, an immutable memtable, or an SSTable on disk. Worst case, a search has to go through all these places before the record is found. Bloom filters, sparse indexes, and compaction strategies help here.

#### Hash Indexes

- **Advantage:** `O(1)` lookups on average.
- **Trade-off:** Useless for range queries.

![Hash index lookup](img/hash-indexes.png)

#### Geospatial Indexes

##### Geohash

Simple way to leverage B-tree indexes for 2D data. Nearby locations often share a geohash prefix.

![Geohash regions](img/geohash.png)

##### Quadtrees

![Quadtree partitioning](img/quadtree.png)

##### R-Trees

![R-tree spatial index](img/r-tree.png)

#### Inverted Indexes

B-tree indexes can help with prefix matches (like `LIKE 'database%'`) or suffix matches (if you index the reversed content). When the pattern could match anywhere within the text, the database may have to scan the entire text of every post.

**Use for full-text search.** Inverted indexes map words to the documents that contain them.

**Trade-offs:**

- Memory overhead to store the indexes.
- Extra work to update the indexes whenever a document changes.

### Index Optimization Patterns

- **Composite index:** Instead of creating multiple indexes, create one index with both columns. Separate indexes are better than no index at all, but the database may still have to merge or intersect their results.

  ![Composite index on two columns](img/composite-index.png)

- **Covering index**

### Choosing an Index

![Flowchart for choosing an index](img/indexes-flowchart.png)

## Caching

Serve data from memory instead of reading from disk. Super fast.

### Where to Cache

#### External Caching

**Default choice for interviews.** A distributed cache (Redis, Memcached, etc.) typically shared by all app servers.

![External cache shared by app servers](img/external-cache.png)

#### Content Delivery Network (CDN)

A CDN is a geographically distributed network of servers that cache content closer to users. Instead of every request traveling to the origin server, a CDN stores copies of the content on edge servers. Think Cloudflare, Akamai, etc.

![CDN edge servers and the origin server](img/cdn.png)

**Interview reminder:** Even though modern CDNs can cache API responses and dynamic content, the safest time to introduce a CDN is when your system serves static media at scale.

#### Client-Side Caching

Cache data close to the requester to avoid unnecessary network calls. This usually means the user's device, like a browser (HTTP cache, `localStorage`) or a mobile app using local memory or on-device storage.

It can also mean caching within a client library. For example, Redis clients cache cluster metadata like which nodes are in the cluster and which slots are assigned to them. That way, the client can route requests directly to the right node without querying the cluster on every operation.

**Trade-off:** When we don't control the client, the cache can go stale with no way for us to invalidate or refresh it.

![Client-side caching](img/client-caching.png)

#### In-Process Caching

Cache data within the app server process itself. It's even faster than distributed caches like Redis since it avoids network calls too.

**Trade-off:** Each server holds its own cache and there's no shared source of truth across caches.

![Separate in-process caches on app servers](img/inprocess-cache.png)

**Use for** small, frequently accessed values that rarely change. Great for speed, but not a replacement for Redis.

### Cache Architectures

This is about **how we read from and write to the cache**. The choice affects performance, consistency, and system complexity.

#### Cache-Aside (Lazy Loading)

**Default choice for interviews.**

1. Check the cache. If the data is there, return it.
2. On a miss, fetch the data from the DB.
3. Store it in the cache and return it.

![Cache-aside read path](img/cache-aside-pattern.png)

**Trade-off:** Cache-aside only caches data when needed, which keeps the cache lean. A cache miss adds latency.

#### Write-Through Caching

The application writes only to the cache. The cache then synchronously writes to the database before returning to the application. **The write does not complete until both the cache and the database are updated.**

This usually requires write-through support out of the box or at the SDK/framework level. The cache _must_ report success only after the data is written to the DB.

![Write-through cache with synchronous database writes](img/write-through-cache.png)

**Trade-offs:**

- Slower writes because both the cache and DB need to be updated.
- Cache pollution because data that may never be read is also cached.
- Possible inconsistency if the cache write succeeds but the DB write fails.

**Use this only when** reads _must_ always return fresh data and the system can tolerate slightly slower writes.

#### Write-Behind (Write-Back) Caching

The application writes only to the cache. The cache batches writes and sends them to the database asynchronously in the background.

![Write-behind cache with asynchronous database writes](img/write-behind-cache.png)

**Trade-off:** Extremely fast writes, but you risk losing them if the cache fails before writing to the DB.

**Use for** workloads that need fast writes and can tolerate occasional data loss, e.g. metrics pipelines and analytics.

#### Read-Through Caching

The cache acts as a smart proxy. Your application never talks to the database directly for reads. On a cache miss, the cache itself fetches the data from the database, stores it, and returns it.

This is the read equivalent of write-through. In both patterns, the cache acts as an intermediary that handles database operations. Read-through manages reads, write-through manages writes.

![Read-through cache fetching data on a miss](img/read-through-cache.png)

**Trade-off:** Centralizes caching logic but adds complexity and needs SDK/framework support, just like write-through. In practice, rarely used outside specialized systems like CDNs.

### Cache Eviction Policies

Caches are memory crunch and therefore an eviction policy is needed to keep cleaning up the cache of data that is no longer frequently read.

#### LRU (Least Recently Used) (Use by default)

LRU evicts the item that has not been accessed for the longest time. It tracks access order using a linked list or ring buffer so the least recently used item can be removed in constant time.

#### LFU (Least frequently used)

LFU evicts the item that has been accessed the least. It maintains a counter for each key and removes the one with the lowest frequency.

This works well when certain keys are consistently popular over time, like trending videos or top playlists. (Otherwise, the cache will end up being updated too often, which has performance implications).

#### FIFO (First In First Out)

FIFO evicts the oldest item in the cache based only on insertion time. It can be implemented with a simple queue, but it ignores usage patterns.

Because it may evict items that are still hot, it is rarely used in real systems beyond simple caching layers.

#### TTL (Time To Live)

TTL is not an eviction policy by itself. Instead, it sets an expiration time for each key and removes entries that are too old. It is often combined with LRU or LFU to balance freshness and memory usage.

TTL is a must have when data must eventually refresh, like API responses or session tokens.

## Contention

Contention is when multiple DB transactions want to read or update the same resource (think row).

### Single DB Node

#### Pessimistic Locks

Think `FOR UPDATE`.

- Assumes contention or a race will eventually happen, so acts in advance.
- **Best for:** High-contention scenarios and write-heavy systems.
- **Trade-off:** Locking can hurt performance.

#### Isolation Levels

How do concurrent transactions in a DB interact?

- `READ UNCOMMITTED`: Can see uncommitted changes from other transactions. Rarely used.
- `READ COMMITTED`: Can only see committed changes. Default in PostgreSQL.
- `REPEATABLE READ`: The same data read multiple times within a transaction stays consistent. Default in MySQL.
- `SERIALIZABLE`: Strongest isolation. Transactions appear to run one after another. Can severely hurt performance, especially under high contention.

#### Optimistic Concurrency Control

Think `compare-and-swap`.

- Optimistically assumes contention or a race will be rare.
- **Best for:** Low-contention scenarios and read-heavy systems.
- **Advantage:** Low overhead when conflicts are rare.

### Multiple DB Nodes

The problem gets significantly harder here. It requires coordination between multiple nodes.

#### Two-Phase Commit (2PC)

The coordinator issues `PREPARE` and `COMMIT` commands to the nodes.

**Trade-off:** Strong consistency guarantees, but coordination can be slow and fragile. Keep it as a **last resort**, but when you need it, you need it!

#### Distributed Locks

Think Redis with a TTL, ZooKeeper, or etcd.

**Top choice for application-level distributed locking** when you want a better user experience. Think seat reservations for a short window of time.

### Contention Patterns

![Patterns for handling contention](img/contention-pattern.png)

## Scaling Reads

When you need to scale reads, follow these steps **in order**:

1. **Optimize reads within your DB** with indexes and denormalization.
2. **Scale your DB horizontally** with read replicas and/or sharding.
3. **Add external caching layers** at the application level and/or via a CDN.

## Redis

An in-memory data structure store.

### Popular Use Cases

- Cache
- Distributed locks
- Rate limiter
- Stream
- Heap
- Geospatial indexes
- Pub/Sub
