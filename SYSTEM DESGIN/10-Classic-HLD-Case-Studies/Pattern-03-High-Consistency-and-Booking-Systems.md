# Pattern 3: High-Consistency & Geo Systems (Payments, BookMyShow, Uber, Rate Limiter)

> When money, last remaining seats, or live driver coordinates are on the line, **Eventual Consistency isn't enough**—learn how ACID, Distributed Locks, Idempotency, and Geo-Indexing work together.

---

## Core Architecture 1: Payment System (Razorpay / Stripe)
- **Non-Negotiable Rule:** **Never lose or double-charge money!** Choose **Relational SQL (PostgreSQL)** with **Double-Entry Ledger** (`debit` + `credit` rows inside one ACID transaction).
- **Idempotency Key:** Client sends `Idempotency-Key` on `POST /pay`; retries return the cached outcome instead of charging twice!
- **Async Reconciliation:** Webhook + background reconciliation job checks PSP (bank/card network) settlement files nightly to catch any edge-case drift.

## Core Architecture 2: Ticketmaster / BookMyShow
- **Asymmetric Traffic:** 99% browsing movies/theaters (serve from **CDN + Redis + Read Replicas**!) vs 1% booking seats (needs strict **Strong Consistency**!).
- **Booking Flow:**
  1. User selects seats $\rightarrow$ Acquire **Redis Lock (`SET seat:show1:A1 user99 NX EX 600`)** OR DB row lock (`SELECT ... FOR UPDATE` + `locked_until` timestamp).
  2. Redirect to Payment Gateway (10-min timer!).
  3. Payment webhook confirms $\rightarrow$ update seat status `BOOKED` inside DB transaction! Timer expires $\rightarrow$ seat becomes `AVAILABLE` again.

## Core Architecture 3: Uber / Ride-Sharing (Geo-Spatial Indexing)
- **Challenge:** Millions of drivers send GPS `(lat, lon)` every 4 seconds; riders ask *"Find 5 nearest drivers within 3km."*
- **Why SQL `WHERE lat BETWEEN ...` fails:** B+Trees index 1D, not 2D proximity efficiently!
- **Solution:** Use **GeoHash** (encodes 2D `(lat, lon)` into a 1D base-32 string where shared prefixes mean nearby squares!) or **QuadTree** / **Redis `GEOADD` + `GEOSEARCH`** in RAM!
- **Matching Flow:** Driver sends pings over WebSocket/HTTP $\rightarrow$ Location Service updates **Redis Geo** (with short TTL!) $\rightarrow$ Dispatch finds nearby drivers & locks 1 driver briefly while offering the ride.

---

## Complete 25-System Checklist (Reference)

- **Tier-1 Must-Know (Freshers / SDE-1):** URL Shortener, Rate Limiter, Notification System, Pastebin, Distributed Cache, BookMyShow / Ticketmaster
- **Core Product Systems:** WhatsApp/Chat, Twitter/News Feed, Instagram, Payment System (Razorpay), Typeahead/Autocomplete, Logging/Monitoring System, CDN
- **Advanced Scale (SDE-2+):** YouTube/Netflix, Uber/Ride-Sharing, Zomato/Food Delivery, Amazon E-Commerce, Google Search, Google Maps, Dropbox/Google Drive, Web Crawler, Slack

---

## ➡️ Next Step

Move to **[Interview Execution & Patterns Framework](../interview-execution/README.md)** to train how to deliver these designs cleanly in a 45-minute live interview!

