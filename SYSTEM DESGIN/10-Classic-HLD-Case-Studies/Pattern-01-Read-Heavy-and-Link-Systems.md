# Pattern 1: Read-Heavy & Link Systems (TinyURL, Pastebin, Autocomplete)

> Master the #1 most-asked SDE-1 System Design (**URL Shortener**) and its siblings (**Pastebin, Distributed Cache, Search Autocomplete**).

---

## Core Architecture 1: URL Shortener (TinyURL) — 100:1 Read-to-Write Ratio
- **Scale Check:** 100M new URLs/month ($\approx 40\text{ writes/sec}$) $\rightarrow$ 10B redirects/month ($\approx 4,000\text{ reads/sec}$).
- **Short Code Length:** Base62 (`a-z, A-Z, 0-9`, 62 chars). $62^7 \approx \mathbf{3.5\text{ Trillion}}$ unique 7-char URLs!
- **How to Generate Unique Short Keys Without Collisions:**
  - *Option A (Best):* Distributed **Counter Service (Zookeeper/Redis range allocator)** hands each app server a batch of 10,000 IDs (`100000..109999`), app converts `id -> Base62` in $O(1)$ with **zero DB collision checks**!
  - *Option B:* Hash (`MD5/SHA256`) first 7 chars $\rightarrow$ on DB unique conflict, append salt & retry.
- **Read Path (Hot Path):**
  `Client -> LB -> App Server -> Check Redis (80/20 rule: cache hot 20% URLs!) -> Cache Miss: Read DB -> Return 302 Found`
  - **`301` vs `302` Redirect (Classic Trap!):** `301 Permanent` makes browsers cache the redirect locally (reduces server load, **loses click analytics!**); `302 Temporary` hits your server every click (enables analytics!).

## Core Architecture 2: Pastebin & Distributed Cache
- **Pastebin:** Identical Base62 URL key generator, **except** large paste text blobs live in **Object Storage (S3)** while metadata `(short_key, s3_url, expires_at)` lives in DB!
- **Distributed Cache:** **Consistent Hashing Ring** with Virtual Nodes + per-shard **LRU/LFU** eviction + replication for HA.

## Core Architecture 3: Typeahead / Search Autocomplete
- **Goal:** Suggest top 5–10 queries as user types each character (`< 50ms`).
- **Structure:** Precomputed **Trie** where **each Trie node caches its Top-5 most frequent completions** (so lookup is $O(\text{prefix\_len})$ without traversing the whole subtree!).
- **Optimization:** Debounce keystrokes (`150ms`), serve from **Redis / Edge Cache** for common prefixes, update Trie weights asynchronously via Kafka logs!

---

## 🎯 Question Progression

1. **Must Master:** Walk through **URL Shortener** end-to-end (Scale math, Base62, Counter vs Hash collisions, Redis cache, `301` vs `302`).
2. **Core:** How do you adapt TinyURL into **Pastebin** cleanly? *(Move text payload to S3; add TTL cleanup).*
3. **Core:** Why does storing **Top-K results directly on each Trie node** make Autocomplete fast?

---

## ➡️ Next Step

Move to **[Pattern 02: Real-Time Feeds & Messaging](./Pattern-02-Real-Time-Feeds-and-Messaging.md)**!

