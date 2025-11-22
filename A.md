# 🗂 Cache Eviction Policies – Data Structures & Mechanics

---

## 1️⃣ LRU (Least Recently Used)

- 📚 `Data Structures`: Doubly Linked List + Hash Map
- ⚡ `How it works`:
    - 🗝 Hash Map → Maps keys → nodes in the linked list for O(1) access
    - 🔗 Doubly Linked List → Maintains order of usage
        - 🏠 Head → most recently used
        - 🏁 Tail → least recently used
    - 🔄 On cache hit → move node to head
    - ❌ On eviction → remove node from tail
  
- ⏱ `Time Complexity`:
    - ⚡ Access: O(1)
    - ➕ Insert/Remove: O(1)
- 💡 `Example in practice`:
    - 🟢 Java `LinkedHashMap`
    - 🟢 Python `OrderedDict`
    - 🟢 Redis `volatile-lru`

---

## 2️⃣ LFU (Least Frequently Used)

- 📚 `Data Structures`: Hash Map + Min-Heap / Doubly Linked List + Frequency Map
- ⚡ `How it works`:
    - 🗝 Hash Map → Key → Node (stores value + frequency) for O(1) access
    - 🔢 Frequency Map → Frequency → List of nodes with that frequency
    - 🏆 Min-Heap or Linked List → Keeps track of the minimum frequency item
    - 🔄 Access → increment frequency, move node to new frequency list
    - ❌ Eviction → remove node with lowest frequency
- ⏱ `Time Complexity`:
    - ⚡ Access: O(1) or O(log n) depending on implementation
    - ➕ Insert/Remove: O(1) amortized with advanced structures
- 💡 `Example`:
    - 🟢 Redis `allkeys-lfu`
    - 🟢 Caffeine Cache in Java

---

## 3️⃣ FIFO (First In, First Out)

- 📚 `Data Structures`: Queue (Linked List or Circular Buffer)
- ⚡ `How it works`:
    - ➕ Enqueue new items at the back
    - ❌ Dequeue oldest items from the front when cache is full
    - 🔧 Optimized → Hash Map + Queue → O(1) lookup + O(1) eviction
- ⏱ `Time Complexity`:
    - ⚡ Access: O(1) to enqueue/dequeue
    - 🔍 Lookup: O(n) unless combined with Hash Map

---

## 4️⃣ TTL / Expiry (Time-To-Live)

- 📚 `Data Structures`: Hash Map + Priority Queue (Min-Heap)
- ⚡ `How it works`:
    - 🗝 Hash Map → Key → value for O(1) access
    - ⏳ Min-Heap → Sorted by expiration time → fastest item to expire is on top
    - 🧵 Background thread or lazy expiration removes expired items
- ⏱ `Time Complexity`:
    - ⚡ Access: O(1)
    - ❌ Eviction: O(log n) for heap removal
- 💡 `Example`:
    - 🟢 Session caches
    - 🟢 Redis `EXPIRE` or TTL commands

---

## 5️⃣ Random Eviction

- 📚 `Data Structures`: Array / List + Hash Map
- ⚡ `How it works`:
    - 🗃 Store keys in a list
    - 🎲 To remove a random item → pick random index in list → remove it
    - 🗝 Hash Map maintains key → value mapping for O(1) access
- ⏱ `Time Complexity`:
    - ⚡ Access: O(1)
    - ❌ Eviction: O(1)
- 💡 `Example`: Rarely used in production because eviction is unpredictable, but extremely simple

---

## ✅ Quick Summary Table with Data Structures

| 🔢 Algorithm | 🗂 Data Structure | 💡 Key Idea |
|-------------|----------------|-------------|
| 🏠 `LRU` | 🔗 Doubly Linked List + 🗝 Hash Map | Track recency of use |
| 🏆 `LFU` | 🗝 Hash Map + 🔢 Frequency Map / Min-Heap | Track access frequency |
| 🕒 `FIFO` | ➕ Queue (+ 🗝 Hash Map) | Track insertion order |
| ⏳ `TTL` | 🗝 Hash Map + ⏳ Min-Heap | Track expiration time |
| 🎲 `Random` | 🗃 Array/List + 🗝 Hash Map | Pick random key for eviction |
