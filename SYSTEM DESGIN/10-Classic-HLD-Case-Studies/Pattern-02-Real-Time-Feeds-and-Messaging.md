# Pattern 2: Real-Time Feeds & Messaging (Chat, News Feed, Notifications)

> Handle real-time bidirectional messaging (**WebSockets**), fan-out to millions of followers (**Hybrid Fan-Out**), and reliable multi-channel alerts (**Kafka + DLQ**).

---

## Core Architecture 1: WhatsApp / Chat System
```text
Sender ──(WebSocket)──► [ Chat Server A ] ──► [ Kafka / Pub-Sub ] ──► [ Chat Server B ] ──(WS)──► Receiver
                              │                                             ▲
                              ▼                                             │
                     [ Cassandra DB ]                              [ Redis: Online Presence ]
                PK: (chat_id, msg_id DESC)                       user:42 -> ChatServerB
```
- **Why WebSockets?** Persistent full-duplex channel (no HTTP polling lag!).
- **Why Cassandra?** Chat is write-heavy append-only ordered by `(chat_id, message_id)`—Cassandra handles high write throughput effortlessly!
- **Offline Users:** If Redis shows Receiver is offline, Chat Server pushes to **Notification Service (FCM/APNs)**; when Receiver reconnects, it syncs missed messages (`msg_id > last_seen_id`).

## Core Architecture 2: Twitter / News Feed (The Fan-Out Trade-off!)
- **Naive (Pure Pull / Fan-Out on Read):** Query all 500 followed users' posts and merge-sort at read time $\rightarrow$ **Too slow!**
- **Fan-Out on Write (Push):** When Alice posts, push `tweet_id` into **every follower's Redis Home Timeline list** immediately $\rightarrow$ Home feed read is $O(1)$!
- **The Celebrity Bottleneck:** If Elon Musk (100M followers) posts, Fan-Out on Write pushes 100M Redis entries—melting the queue!
- **✅ Hybrid Fan-Out (Production Solution):**
  - Normal users ($< 10\text{k}$ followers) $\rightarrow$ **Fan-Out on Write** into followers' Redis feeds.
  - Celebrities $\rightarrow$ **Fan-Out on Read** (merge celebrity tweets from cache at read time!).

## Core Architecture 3: Notification System (Email, SMS, Push)
- **Flow:** `App -> Notification API -> Kafka Topics (email, sms, push) -> Workers -> 3rd-Party Providers (SendGrid, Twilio, FCM)`.
- **Critical Details:** User preference check (`do_not_disturb`), **Rate Limiting** (prevent notification spam), **Idempotency** (prevent duplicate alerts), and **Exponential Backoff + DLQ** on provider failure!

*(Note: **Instagram / YouTube / Netflix** combine these with **S3 + Transcoding Workers** [chunking video into HLS `.m3u8` adaptive bitrates 360p/720p/1080p] + **CDN Edge Caching**).*

---

## 🎯 Question Progression

1. **Must Master:** Why does **Twitter/News Feed** use **Hybrid Fan-Out** instead of pure Push or pure Pull?
2. **Core:** Trace how **WhatsApp** delivers a message when User B is online vs offline (1:1 and small Group Chat).
3. **Core:** Sketch **Notification System** with Kafka, Preferences, Retries, and Dead-Letter Queue.

---

## ➡️ Next Step

Move to **[Pattern 03: High-Consistency & Booking Systems](./Pattern-03-High-Consistency-and-Booking-Systems.md)**!

