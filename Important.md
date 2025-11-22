# 1️⃣ ⚡ Method-Level Caching with Spring & Redis

## Spring caching with Redis:

- 🛠 **Dependencies:** `spring-boot-starter-cache` + Redis
- 📍 **Usage:** Works at **method** or **service level** using annotations like `@Cacheable`, `@CachePut`, `@CacheEvict`
- 💡 **Example:** Caching the result of `userService.getUserById(1)` so the next call is faster
- 🗄 **Note:** Redis is just a storage for cached method results
- ❌ **Not required:** Redisson
- ❌ **Not related to:** Hibernate entities

``` java

# ================================
# Spring Boot Redis Cache Config
# ================================

spring:
  # ------------------------------
  # Cache configuration
  # ------------------------------
  cache:
    type: redis                   # Use Redis as the caching provider
    redis:
      time-to-live: 600000        # Default TTL (Time To Live) for cache entries in milliseconds (10 minutes)
      cache-null-values: false    # Do not cache null values returned by methods

  # ------------------------------
  # Redis connection settings
  # ------------------------------
  redis:
    host: localhost               # Redis server hostname
    port: 6379                    # Redis server port
    password:                     # Redis password (leave empty if none)
    
    # ----------------------------
    # Connection pool settings (Jedis)
    # ----------------------------
    jedis:
      pool:
        max-active: 10            # Maximum number of connections in the pool
        max-idle: 5               # Maximum number of idle connections
        min-idle: 1               # Minimum number of idle connections
        max-wait: -1ms            # Maximum time to wait for a connection from the pool (-1 = indefinite)

# ------------------------------
# Optional: Logging for debugging cache
# ------------------------------
logging:
  level:
    org.springframework.cache: DEBUG   # Enable debug logs for cache operations

@Cacheable("users")
public User getUserById(Long id) {
    return userRepository.findById(id).orElse(null);
}


```

---

### 📝 How It Works

- ⚡ `Caches method results`
- 👀 `Not aware of database or entities` — stores whatever the method returns
- 🗝 Redis will store the `User` object returned by this method, keyed by ID
- 🔁 If you call `getUserById(1)` again, Spring returns the cached object **instead of executing the method**

⚠️ **Important:**
- 🚫 Spring Cache does `not know` about `the database row`
- 🔄 If the database changes, cache won’t update `unless manually evicted/updated`

---

### 1️⃣ What Spring Cache Actually Sees

- 🔍 `@Cacheable` only knows **what the method returns**
- 📦 The method returns a `User` object (all fields may be included)
- 💾 Spring Cache stores this object in Redis as a **blob of data**, keyed like `users::1`
- ❌ Redis has **no knowledge** of tables, rows, primary keys, or relationships
- 🗨 Spring Cache logic:
  > “Here’s some object. Store it with this key. Return it if someone asks with this key.”


---

## 🗂 Serialization in Spring Cache with Redis

### 🔹 What is serialization?
- 💻 It’s the process of `converting an object into a format` that can be stored (like in Redis) or sent over the network.
- 🧳 Think of it as `“turning your object into a string of bytes”` so it can be saved and later read back.

### 🔹 Why is it needed for caching?
- ❌ Redis doesn’t understand Java objects directly.
- ⚡ Spring needs to `serialize your method’s return value` before putting it into Redis.
- 🔄 Later, when you retrieve it, Spring `deserializes it back into a Java object`.

### 🔹 Common formats used
- 📄 `JSON` – human-readable, works well for most objects
- 🏷 `Java serialization` – default, binary format
- ⚡ `Other formats` – like Kryo or Protostuff (more advanced, faster)

### 🔹 Things to keep in mind
- ✅ Your cached objects must be `serializable` (implement `Serializable` if using Java serialization)
- ⚠ Complex objects with relationships (e.g., Hibernate entities) may need `special handling`
- ⏱ Serialization affects `performance`: JSON is slower than binary but easier to read/debug

### 🔹 Important note
- Spring handles `serialization, storing, and fetching` from Redis automatically
- 🛠 You `don’t need to write custom cache code` unless you want `custom serialization` or special cache behavior
- ✔ Just make sure your objects are `serializable` if you use Java serialization

---



# 2️⃣ Hibernate/JPA + Redis + Redisson

### 🔹 Overview
- 🏛 `Uses:` Hibernate second-level cache
- 🗄 `Level:` Works at the `entity/database row level`
- 💡 `Example:` Caching the `User` entity so `entityManager.find(User.class, 1)` doesn’t hit the database repeatedly
- 🛠 `Redis stores:` Cached entities
- ⚡ `Redisson required:` Or another Hibernate Redis provider to connect Hibernate with Redis
- 🌐 `Supports:` Distributed caching across multiple app instances

---

``` java

pom.xml Dependency
 - add  Redisson Hibernate integration for second-level cache 
 
 
# ================================
# Hibernate Second-Level Cache with Redis (Redisson)
# ================================

spring:
  jpa:
    properties:
      hibernate:
        # ------------------------------
        # Enable second-level cache
        # ------------------------------
        cache:
          use_second_level_cache: true                # Enable Hibernate 2nd-level cache
          region:
            factory_class: org.redisson.hibernate.RedissonRegionFactory  # Use Redisson as cache provider
 
  # ------------------------------
  # Redis connection for Redisson
  # ------------------------------
  redis:
    host: localhost               # Redis server hostname
    port: 6379                    # Redis server port
    password:                     # Redis password (leave empty if none)

# ------------------------------
# Optional: Additional Redis/JPA tuning
# ------------------------------
# You can configure TTL, max idle connections, or other Redisson properties here if needed.



🔑 RedissonRegionFactory connects Hibernate’s second-level cache with Redis / Tells Hibernate to use Redis via Redisson.



@Entity
@Cacheable
@Cache(usage = CacheConcurrencyStrategy.READ_WRITE) // enables Hibernate caching for this entity
public class User {

    @Id
    private Long id;
    
    private String name;
}    
```

### 🔹 How it Works
- 📦 Caches the `actual entity rows` (database-level objects)
- 🔁 `Reads:` Hibernate fetches from Redis first
- ✏️ `Writes/Updates:` Hibernate updates Redis automatically
- 🌍 Works across `multiple app instances` because Redis is shared
- 🗝 Redis stores the entity keyed by its `primary key`
- ⏩ Next time any app instance asks for `User` with `id=1`, Hibernate fetches from Redis instead of hitting the database

---

### 🔹 Why this is different from method-level caching
- 🧠 Hibernate second-level cache stores `entity state in a structured way`, linked to:
    - `Database table`
    - `Primary key`
    - `Versioning`
- 🛠 Hibernate knows:
    - 🏷 This object comes from the `User` table
    - 🔑 Its primary key is `id=1`
    - 🔄 It’s part of a transaction, so updates `invalidate the cache automatically`
- ⚠ Redis itself just stores bytes — it doesn’t know `“this corresponds to a DB row in the User table”` unless the provider (`Hibernate + Redisson`) handles it  

---

| Feature                          | Method-Level Caching ⚡                | Hibernate 2nd-Level Cache 🏛 (Redis + Redisson) |
|----------------------------------|--------------------------------------|------------------------------------------------|
| What is cached                    | 📦 Method return values               | 🗄 Entity/database rows                         |
| Awareness of DB                   | ❌ None                               | ✅ Yes (table, PK, version)                    |
| Works across multiple instances   | ⚠ Only if you manually share & manage | 🌐 Yes, automatic via Redis & Redisson        |
| Cache invalidation                | 🛠 Manual                             | 🔄 Automatic with transaction & Hibernate     |
| Useful for                        | 👤 Single app instance or per-method optimization | 🌍 Distributed systems, multiple instances |

---

# 🛡 Hibernate Cache Concurrency Strategies

---

## 1️⃣ READ_ONLY
- 🏷 `Use when:` Data never changes (e.g., country codes, fixed product categories)
- ⚡ `Behavior:` Cached once, never updated. Any attempt to update the entity throws an exception.
- ✅ `Good for:` Static reference data
- 🌐 `Distributed cache impact:` Safe — no invalidation needed

---

## 2️⃣ READ_WRITE
- 🏷 `Use when:` Data can change, and you want safe caching across services or threads
- ⚡ `Behavior:` Uses transactional locks to prevent stale reads. Updates invalidate the cache entry, so other services get the fresh value
- ✅ `Good for:` Most entities where data can change (e.g., Product price, User info)
- 🌐 `Distributed cache impact:` Works well with Redis/Redisson — updates in one service propagate to others

---

## 3️⃣ NONSTRICT_READ_WRITE
- 🏷 `Use when:` Data changes occasionally, but it’s okay if other services see slightly stale data for a short time
- ⚡ `Behavior:` Does not use strict locks. Cache may briefly return stale data after an update
- ✅ `Good for:` Performance-sensitive data where perfect freshness is not critical
- 🌐 `Distributed cache impact:` Updates propagate, but other services might read slightly old values briefly

---

## 4️⃣ TRANSACTIONAL
- 🏷 `Use when:` You have a fully transactional cache provider (rare, mostly for JTA)
- ⚡ `Behavior:` Integrates with global transactions. Guarantees strong consistency
- ✅ `Good for:` Special cases with distributed transactions
- 🌐 `Distributed cache impact:` Ensures cache is always consistent with the DB, but more complex to set up

---

## ✅ Simple Rule of Thumb

| Strategy                 | Data Type / Use Case                  | Freshness Guarantee                       |
|---------------------------|-------------------------------------|------------------------------------------|
| `READ_ONLY`               | Static data                          | Always fresh (no updates)                |
| `READ_WRITE`              | Frequently updated data              | Strong consistency                        |
| `NONSTRICT_READ_WRITE`    | Occasionally updated data            | May be slightly stale                     |
| `TRANSACTIONAL`           | Highly transactional environments    | Strong consistency with JTA               |

---

## 💡 Microservices Recommendation (Redis + Redisson)
- `READ_WRITE` → For entities that are shared/updated across services
- `READ_ONLY` → Fine for static reference data
- `NONSTRICT_READ_WRITE` → For performance-sensitive entities, but some staleness is possible  
