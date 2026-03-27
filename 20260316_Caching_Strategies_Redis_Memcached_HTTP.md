type: Atomic_Note
tags: [caching, performance, redis, memcached, http, system-design]
links: ["[[20260316_Distributed_Systems_and_Architecture]]", "[[20260316_Languages_and_Web]]", "[[Index_System_Design]]"]

# Caching: HTTP, Redis, and Memcached

> Context: What is caching, how does it work across different layers of the stack, and what is the difference between Redis and Memcached?

From the combined perspectives of **Mark Nottingham** (co-author of the HTTP/1.1 Caching RFC) and **Martin Kleppmann** (Data-Intensive Applications), caching is the ultimate trade-off in computer science: trading memory (space) to save latency and CPU cycles (time). 

Because the speed of light limits how fast data can travel, and disk I/O is astronomically slower than RAM, a scalable system must cache data at multiple layers. We divide this broadly into **HTTP Caching** (The Edge/Client) and **Application Caching** (The Backend).

---

## 1. HTTP Caching (The Edge & The Client)

HTTP caching prevents requests from ever reaching your application code or database in the first place. It happens in the user's browser, at the CDN (Cloudflare, Fastly), or at a Reverse Proxy (Varnish, Nginx).

It is governed entirely by HTTP Headers:

### A. Expiration (The Time Limit)
The server tells the client: *"This file is good for the next X seconds. Don't bother asking me for it again until time runs out."*
- **`Cache-Control: max-age=3600`**: The resource can be cached by anyone (browser or CDN) for 1 hour.
- **`Cache-Control: private, max-age=60`**: Only the user's personal browser can cache this (useful for user profiles), not the public CDN.
- **`Cache-Control: no-store`**: Never cache this (e.g., bank balances).

### B. Validation (The "Did it change?" Check)
If the `max-age` expires, the browser still doesn't want to download a massive 5MB image if it hasn't changed. It uses conditional requests:
- **`ETag`**: The server sends a unique hash of the file (e.g., `ETag: "xyz123"`). When the cache expires, the browser sends a tiny request: `If-None-Match: "xyz123"`. If the file on the server hasn't changed, the server responds with a tiny `304 Not Modified` (empty body). The browser happily reuses its local file.
- **`Last-Modified`**: Similar concept, but uses a timestamp instead of a hash (`If-Modified-Since: Tue, 15 Nov 1994...`).

---

## 2. Application Caching (The Backend)

When a request inevitably bypasses the HTTP cache and hits your backend code, querying the primary database (PostgreSQL/MySQL) is the next bottleneck. To prevent disk reads and heavy `JOIN` calculations, backend servers store the computed results in an in-memory datastore.

There are two undisputed kings of in-memory caching: **Memcached** and **Redis**.

### Memcached (The Simple Workhorse)
Created in 2003, Memcached was designed to do one thing flawlessly: store strings in RAM as key-value pairs.
- **Data Structures:** Only strings. If you want to store a database row, you must serialize it to JSON first.
- **Architecture:** Multi-threaded. It can utilize multiple CPU cores easily.
- **Volatility:** It is purely in-memory. If the server restarts, all data is permanently destroyed.
- **Use Case:** Perfect for highly distributed, simple caching of HTML fragments, API JSON responses, or session tokens where data loss on reboot is perfectly acceptable.

### Redis (The Swiss Army Knife)
Created in 2009, Redis (Remote Dictionary Server) took the concept of Memcached and supercharged it. It is the modern industry standard.
- **Data Structures:** Redis natively understands complex types. You can store Strings, Lists, Sets, Sorted Sets (leaderboards), Hashes, and Geospatial coordinates. You can append to a list without downloading the whole list to your app.
- **Architecture:** Single-threaded event loop (like Node.js). It processes one command at a time, meaning operations are inherently atomic (no race conditions).
- **Persistence:** Redis can snapshot its data to disk (RDB) or write an append-only log (AOF). If the server reboots, it loads the data back from disk.
- **Advanced Features:** Built-in Pub/Sub (message broadcasting), Lua scripting, and Transactions.
- **Use Case:** Leaderboards, rate limiting, job queues, session stores, and complex object caching.

---

## 3. The Hardest Problem: Cache Invalidation

*"There are only two hard things in Computer Science: cache invalidation and naming things."* — Phil Karlton

If you cache a user's profile for 1 hour, and they update their profile picture 5 minutes later, they will see the old picture for 55 minutes. How do you fix this?

### Cache-Aside (Lazy Loading)
1. App asks Cache for `user:1`.
2. Cache misses.
3. App queries Database.
4. App writes result to Cache with a TTL (Time-To-Live) of 1 hour.
5. **The Invalidation:** When the user updates their picture, the App's update function explicitly calls `DEL user:1` on the cache. The next read will cause a cache miss and fetch the fresh data.

### Write-Through
The App writes data directly to the Cache, and the Cache synchronously writes it to the Database. Reads are always lightning fast, but writes suffer higher latency.

### Eviction Policies (Memory Management)
When Redis/Memcached runs out of RAM, how does it decide what to delete?
- **LRU (Least Recently Used):** Drops the data that hasn't been accessed in the longest time. (The most common default).
- **LFU (Least Frequently Used):** Drops the data that is accessed the least often, regardless of recency.