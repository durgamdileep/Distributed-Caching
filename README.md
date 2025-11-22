# 🌐 Distributed Caching

A `distributed cache` is a caching system where cached data is stored across multiple servers or nodes, rather than on a single machine. This allows multiple applications or services to access, share, and update the data efficiently and consistently.

---

## 1️⃣ First-Level Cache (Hibernate / JPA)

- `Automatic:` ✅ Yes, it’s enabled by default.
- `Scope:` 🏷️ Per Session (Hibernate) or EntityManager (JPA).
- `Lifetime:` ⏳ Only lasts within a single session/transaction.
- `Sharing:` ❌ Cannot be shared across sessions or application instances.
- `Behavior:` 🔄 If you fetch the same entity twice in the same session, Hibernate will use the cache instead of querying the database again.

---

## 2️⃣ Second-Level Cache

- `Explicit configuration required:` ⚙️ Yes, you need to enable it and choose a provider (Ehcache, Hazelcast, Infinispan, Redis, etc.).
- `Scope:` 🌐 Across SessionFactory, so multiple sessions in the same application can use it.
- `Lifetime:` ⏳ Lives as long as the cache provider holds the data.
- `Sharing:`
    - Local provider: Only shared within the same application instance.
    - Distributed provider: Shared across multiple application instances or services. ✅ This is when it becomes a distributed cache

> `Note:` If you configure Hibernate’s second-level cache to use Redis as the cache provider:
> - ✅ Acts as a second-level cache.
> - ✅ Because Redis is a centralized store, it also becomes a `distributed cache`, shared across multiple application instances.  
    > `Important:` Just adding Redis to your Spring Boot app does **not** automatically enable Hibernate second-level cache. You still need to enable it in Hibernate and point it to Redis.

---

## ⚡ Why Do We Use Distributed Caching?

1️⃣ `Performance Improvement`
- ⚡ Frequently accessed data (like user sessions, product details, or configuration) is stored in memory, which is much faster than querying a database.
- 💻 Reduces database load, resulting in faster response times.

2️⃣ `Scalability`
- 📈 In a distributed system or microservices architecture, multiple application instances may run simultaneously.
- 🔄 Distributed cache allows all instances to share the same cached data, avoiding redundant caching.
- ⚖️ Helps the system scale horizontally without performance degradation.

3️⃣ `High Availability`
- 🛡️ Distributed caches (like Redis Cluster, Hazelcast, or Memcached) support replication and failover.
- 🔁 If one node fails, other nodes can serve the cached data, improving fault tolerance.

4️⃣ `Data Consistency Across Services`
- 🔗 In microservices, multiple services may need access to the same data.
- ✅ Distributed caching ensures all services see the same cached value, avoiding inconsistencies that might occur with local caches.

5️⃣ `Reduced Latency`
- 🚀 Data stored in `memory` is `retrieved faster` than from a `disk-based database`.
- ⏱️ Especially important for real-time applications like online gaming, e-commerce, or financial trading apps.

`Conclusion:`  
Use distributed caching to `share frequently used data`, `reduce database load`, `increase speed`, and `improve system scalability and reliability`.

---

## 🕒 When Should We Use Distributed Caching?

1️⃣ `High Read Load Across Multiple Instances`
- 📊 When multiple servers or services frequently read the same data.
- Example: Product catalog in an e-commerce app, user profile data in a social network.
- 🔁 Reduces repeated database hits and improves response time.

2️⃣ `Shared Data Across Services`
- 🌐 In microservices architectures, multiple services may need the same data.
- 🔄 Distributed cache allows all services to share cached data instead of querying the database independently.

3️⃣ `Expensive or Slow Data Access`
- 🏋️‍♂️ When database queries are slow or computations are expensive, caching the result in memory saves time.
- Example: Aggregated reports, search results, or computed analytics.

4️⃣ `Need for Horizontal Scalability`
- ⚖️ When the application runs on multiple servers or containers, a local cache per instance cannot ensure consistency.
- 🌐 Distributed cache ensures all instances see the same cached data.

5️⃣ `Session or User Data Across Instances`
- 👥 Web applications often store user session information.
- 💾 If your app is load-balanced across multiple servers, storing sessions in a distributed cache (like Redis) allows any server to access any user’s session.

6️⃣ `Improving Availability`
- 🛡️ Some distributed cache systems (Redis Cluster, Hazelcast) replicate data across nodes.
- 🔁 This ensures data availability even if one server fails.

`Conclusion:`  
Use distributed caching when you need `fast access to shared or frequently read data`, reduce database load, and `maintain consistency across multiple servers or services`.

---

## 🛒 Example: Your E-commerce System

### 📌 Scenario

You have multiple microservices running on different ports:

- `Product Service:` 9091, 9092, 9093
- `Inventory Service:` 9094, 9095
- `Order Service:` 9096, 9097, 9098, 9099

Each service may need access to the same data:

- 📝 `Product details` (name, price, description) → Product Service
- 📦 `Stock levels` → Inventory Service
- 🛍️ `Orders` → Order Service

---

### ❌ Without Distributed Cache

- Each service instance has its own cache or queries the database directly.
- Example: `Product Service 9091` caches a product, `9092` has a different cache, `9093` queries the database again.

**Problems:**

- ⚠️ `Data inconsistency:` 9091 might have old product info, 9092 has updated info.
- 💥 `Database overload:` Each instance queries the database separately.
- 📉 `Hard to scale:` Adding more instances doesn’t improve performance much because each hits the DB independently.

---

### ✅ With Distributed Cache (e.g., Redis)

- 🌐 All services share the same cache store.
- `Product Service 9091, 9092, 9093` all get product info from Redis.
- `Inventory Service 9094, 9095` can also check Redis for stock levels.
- `Order Service 9096–9099` can read product or inventory data from the same cache.

**Benefits:**

- ⚡ `Faster responses:` Memory access is quicker than database queries.
- 🔗 `Consistency:` All service instances see the same up-to-date data.
- 📈 `Scalability:` Adding more instances (`909x, 909y, …`) is easy—no extra database load.
- 🛡️ `Fault tolerance:` If one service instance fails, others continue serving data from cache.

---

### 🌟 Key Point in E-commerce Terms

The distributed cache acts as a **shared memory** for all services.

- 🏷️ `Product info`, `stock levels`, and frequently read data are accessed quickly by any service instance.
- 🚀 This allows your system to handle **more users and traffic** without overloading the database.

---

## 🗂️ Types of Caching

### A. 🏠 Local Cache (In-Memory)

- 💾 Stored **inside the application itself**
    - Examples: `HashMap` in Java, or using `Caffeine` / `Ehcache`
- ⚡ Fastest access since it’s in the **same memory** as your app
- 🌐 Scope: Only the **current application instance** can access it
- 📌 Example: Hibernate `First-Level Cache`

### B. 🔄 Second-Level Cache (Hibernate / JPA)

- 🏷️ Shared **within the same application instance** or across instances if backed by Redis, Hazelcast, etc.
- 📦 Stores frequently used entities to reduce database access
- 📌 Example: Hibernate caching **product data using Redis**


### C. 🌐 Distributed Cache

- 💾 Stored in an **external system** that multiple application instances can access
- ⚡ Allows **fast access** and **data consistency** across multiple services
- 🔹 Examples:
    - `Redis` – in-memory key-value store, supports TTL, pub/sub, clustering
    - `Memcached` – in-memory cache, simple key-value store, lightweight
    - `Hazelcast` / `Infinispan` – distributed, can store objects, supports clustering

---

## 📝 Example: Hibernate 2nd-Level Cache with Redis

### 📌 Scenario

**Microservices setup:**

- `Product Service:` 9091, 9092, 9093
- `Inventory Service:` 9094, 9095
- `Order Service:` 9096, 9097, 9098

**Each service:**

- ⚙️ Configured Redis on the same port (`64379`)
- ✅ Enabled Hibernate second-level cache in `application.yaml`

**Expectation:** Distributed caching across all services

**Observation:** ❌ It’s **not distributed caching** — each service caches independently.

---

### ❗ Why This Is Not Distributed Caching

- 🏷️ Hibernate 2nd-level cache is **per service JVM**
- 🏭 Each microservice has its own Hibernate `SessionFactory`
- 🔄 Second-level cache works **inside that session factory only**
- ⚠️ Hibernate does **not automatically notify other services** when its cache changes

---

### 💾 Redis is Just a Storage

- 🗄️ Hibernate can store cached entities in Redis
- ⚠️ But by default, Hibernate only uses Redis as a **local cache store**, not a fully shared distributed cache
- 🔁 Updates in one service don’t automatically invalidate or update cache in other services unless you configure **distributed cache region settings** and **eviction** properly

---

### ✅ True Distributed Caching Needs Proper Setup

- 🔌 Use a Hibernate caching provider that **supports distributed caching with Redis**, like **Redisson**
    - `Redisson:` Connects Hibernate to Redis, allowing multiple services to share the same cached data

- ⚙️ Configure cache **regions, TTL, and eviction** properly so that:
    - 🔄 Updates in one service invalidate cache in others
    - 🌐 All services share the same cached data

---

# 🗂 Cache Eviction Policies / Algorithms

---

## 1️⃣ LRU (Least Recently Used)

- ⚡ `How it works`:  
  LRU evicts the item that hasn’t been accessed for the longest time.  
  It assumes that items accessed recently will likely be accessed again soon.  
  Every time you access an item in the cache, it becomes the `most recently used`. When the cache is full, the `least recently used` item is removed.

- 📝 `Example`:  
  Cache size: 3  
  Access sequence: A, B, C, A, D

- ➕ Add A → Cache: [A]
- ➕ Add B → Cache: [A, B]
- ➕ Add C → Cache: [A, B, C]
- 🔁 Access A → Cache: [B, C, A] (A becomes most recently used)
- ➕ Add D → Cache is full, remove least recently used → B removed → Cache: [C, A, D]

- 🏷 `Use case`:  
  Great for scenarios where recently accessed data is likely to be accessed again, e.g., web page caching, Redis `volatile-lru`.

---

## 2️⃣ LFU (Least Frequently Used)

- ⚡ `How it works`:  
  LFU evicts the item that has been accessed the fewest times.  
  It assumes that items accessed frequently in the past will likely be accessed again.  
  Each item keeps a count of how many times it was accessed. When the cache is full, the item with the lowest access count is removed.

- 📝 `Example`:  
  Cache size: 3  
  Access sequence: A, B, A, C, B, D

- ➕ Add A → Cache: [A(1)]
- ➕ Add B → Cache: [A(1), B(1)]
- 🔁 Access A → Count of A increases → [A(2), B(1)]
- ➕ Add C → Cache: [A(2), B(1), C(1)]
- 🔁 Access B → Count of B increases → [A(2), B(2), C(1)]
- ➕ Add D → Cache full → Evict least frequently used → C(1) removed → Cache: [A(2), B(2), D(1)]

- 🏷 `Use case`:  
  Ideal when some items are rarely used, and you want to keep `popular items` longer.

---

## 3️⃣ FIFO (First In, First Out)

- ⚡ `How it works`:  
  FIFO evicts the oldest item in the cache, i.e., the one that was added first.  
  It doesn’t consider how often or recently an item was used.

- 📝 `Example`:  
  Cache size: 3  
  Access sequence: A, B, C, D

- ➕ Add A → Cache: [A]
- ➕ Add B → Cache: [A, B]
- ➕ Add C → Cache: [A, B, C]
- ➕ Add D → Cache full → Remove oldest (A) → Cache: [B, C, D]

- 🏷 `Use case`:  
  Very simple and predictable. Works in situations where order of arrival matters more than usage frequency.

---

## 4️⃣ TTL / Expiry (Time-To-Live)

- ⚡ `How it works`:  
  Each cached item has a time limit (TTL). Once the TTL expires, the item is automatically removed.  
  Doesn’t depend on usage frequency or recency.

- 📝 `Example`:  
  Cache size: 3, TTL: 5 seconds

- ➕ Add A → Cache: [A] (expires in 5 seconds)
- ➕ Add B → Cache: [A, B]
- ⏳ Wait 6 seconds → A and B automatically removed → Cache: []

- 🏷 `Use case`:  
  Perfect for temporary data, like sessions, tokens, or API responses that should expire after a certain time.

---

## 5️⃣ Random Eviction

- ⚡ `How it works`:  
  When the cache is full, a random item is removed.  
  Very simple, doesn’t track recency or frequency.

- 📝 `Example`:  
  Cache size: 3, items: [A, B, C]

- ➕ Add D → Randomly remove one of A/B/C → Suppose B removed → Cache: [A, C, D]

- 🏷 `Use case`:  
  Extremely simple to implement. Usually not ideal, because it can remove items that are frequently used.

---
# 🗂 Cache Eviction Policies / Algorithms

| Algorithm | How it Works ⚡ | Use Case 🏷 | Pros ✅ | Cons ⚠ |
|-----------|----------------|------------|--------|--------|
| `LRU` (Least Recently Used) | 🔄 Evict the data that hasn’t been accessed for the longest time | 📈 Frequently used; Redis default eviction policy: volatile-lru, allkeys-lru | ⭐ Keeps frequently accessed recent data | ⚠ Needs tracking of access order |
| `LFU` (Least Frequently Used) | 📊 Evict the data that is accessed the fewest times | 📉 Good when some items are rarely used | 🌟 Keeps most popular items | ⚠ Can keep old items that were once popular |
| `FIFO` (First In, First Out) | 🕰 Evict the oldest cached data first | 🔁 Simple, predictable, but may remove frequently used items | ✅ Simple, predictable | ⚠ May remove frequently used items |
| `TTL / Expiry` | ⏱ Data automatically expires after a set time | ⏳ Session data, tokens, temporary cache | ✅ Great for temporary data | ⚠ Doesn’t account for usage patterns |
| `Random Eviction` | 🎲 Evict random keys | ❓ Very simple; not ideal for most cases | ✅ Extremely simple | ⚠ Unpredictable, may remove important items |

---


# 🗄️ Redis & Redisson Caching Overview

## 1️⃣ Redis

- ⏱ **TTL (Time-To-Live)**: Built-in. You can set expiry for keys (`EXPIRE` command or `@RedisCache` annotations).

- 🗂 **LRU / LFU Eviction Policies**: Built-in. You can configure Redis with:
  - 🔹 `volatile-lru` – evict **least recently used keys with TTL set**
  - 🔹 `allkeys-lru` – evict **least recently used keys regardless of TTL**
  - 🔹 `volatile-lfu` / `allkeys-lfu` – evict **least frequently used keys**

- 🎲 **Random Eviction**:
  - 🔹 `volatile-random` / `allkeys-random`

- ✅ **No need to implement your own lists or counters** — Redis manages it internally.

---

## 2️⃣ Redisson

- 🔄 Uses Redis under the hood, supports:
  - ⏳ TTL for entries
  - 🗂 LRU / LFU eviction policies (configured in **Redisson or Redis**)

- 🏗️ Can be integrated directly with **Hibernate second-level cache**, so caching strategy + eviction works automatically.

---

## ⚙️ Important Notes

- 🛠 **Eviction algorithms** (`volatile-lru`, `volatile-lfu`, `allkeys-random`, etc.) are **configured on the Redis server**:
  - Either in `redis.conf` or via CLI (`CONFIG SET`).
  - Spring Boot / Redisson **does not control the eviction algorithm**.

- ⏳ **TTL (Time-To-Live)** per cache entry is the **only caching property configured in Spring Boot YAML**.

---



# 🔑 Redis Cache Key Prefix (`use-key-prefix`)

### What it does
- ➕ **Adds the cache name / region as a prefix to every Redis key**.

---

### Why it’s useful
- 🚫 **Prevents key collisions** between different caches or services.
- 🔍 **Makes it easy to identify cache keys** in Redis.
- 🌐 **Important in distributed caching** with multiple microservices.

---

### Example
- **Cache name / region**: `products`
- **Key**: `42`

| Prefix Setting       | Redis Key     |
|---------------------|---------------|
| ❌ Without prefix    | `42`          |
| ✅ With prefix       | `products::42`|

---

### Key Points
- 🏷 **Cache name / region** is set in the entity annotation:
``` java
@Cache(usage = CacheConcurrencyStrategy.READ_WRITE, region = "products")
```
- ⏩ use-key-prefix: true → automatically prefixes keys with the region name.
- 🔑 Ensures unique keys in Redis and `avoids collisions between different entities`.

### ✅ Rule of Thumb
- Always set use-key-prefix: true in `distributed systems to avoid conflicts`.

---


## ⚠️ Cache Invalidation

### 🔹 Problem
- Cached data can become **stale** if the **database updates**.

### 🔹 Solutions

1. ⏱ **Time-based expiry (TTL)**
  - Automatically removes cache entries after a specified duration.

2. 🧹 **Manual eviction**
  - Explicitly remove or update cache when the database changes.

3. 📣 **Event-driven**
  - Use mechanisms like **Redis Pub/Sub** to notify other instances about changes.

---

### 🔹 Cache Aside Pattern (Lazy Loading)

1. 🔍 **Check the cache first**.
2. 🗄️ **If missing, fetch from DB**.
3. 💾 **Store the result in cache**.
4. ✅ Commonly used in **Redis-based caching setups**.

---

## 🔄 Caching Patterns: Read-Through / Write-Through / Write-Behind

| Pattern | How it Works | Use Case | Implementation |
|---------|-------------|---------|----------------|
| 📖 `Read-Through` | 🔍 Cache automatically loads from DB if a miss occurs. | ✅ Simplifies application logic. | 🗂 Standard Hibernate second-level cache (`READ_WRITE`) |
| ✍️ `Write-Through` | 💾 Writes go to `cache` and `DB` simultaneously. | 🔄 Keeps cache consistent. | 🗃️ Standard Hibernate `save()` + `READ_WRITE` cache |
| 📝 `Write-Behind (Write-Back)` | 🕓 Writes go to `cache` first; `DB` updated asynchronously. | ⚡ Improves write performance but carries a risk of data loss. | ⏳ Manual `RMapCache` + scheduled flush |

---

## ⚙️ Special Considerations for Distributed Systems

- 🌐 `Consistency:` Ensure all instances see the same data.
- 🔄 `Concurrency:` Avoid `cache stampede` (many requests missing the cache at once).
  - Solutions: locking, request coalescing, probabilistic early expiration.
- 🛡️ `Fault tolerance:` Use Redis cluster or replication to ensure availability if a node fails.
