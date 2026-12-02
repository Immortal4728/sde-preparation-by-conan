# Pattern 2: DNS, DHCP, CDN & "What Happens When You Type google.com?"

> Trace the #1 most famous networking interview question end-to-end—covering **DNS**, **DHCP**, **ARP**, **TCP**, **TLS**, **CDN**, and **Browser Rendering**.

---

## Core Technical Intuition

### 1. DNS (Domain Name System — Phonebook of the Internet, Port 53)
- **Hierarchy & Resolution (Cache check $\rightarrow$ Recursive Resolver $\rightarrow$ Iterative Root/TLD/Authoritative):**
  1. Browser Cache $\rightarrow$ OS `/etc/hosts` & Cache $\rightarrow$ Router Cache $\rightarrow$ **ISP/Public Recursive Resolver (`8.8.8.8`)**.
  2. Resolver queries **Root Server (`.`)** *(returns TLD `.com` IP)* $\rightarrow$ **TLD Server (`.com`)** *(returns `google.com` Authoritative NS)* $\rightarrow$ **Authoritative Name Server** *(returns actual IP!)*.
  3. Cached using **TTL (Time-To-Live)**.
- **Key DNS Records:** `A` (IPv4), `AAAA` (IPv6), `CNAME` (Alias $\rightarrow$ domain), `MX` (Mail server), `NS` (Name server).

### 2. DHCP (Dynamic Host Configuration Protocol) — DORA Flow
Assigns IP address, Subnet Mask, Default Gateway, and DNS Server automatically when joining Wi-Fi:
**D**iscover (Client broadcast) $\rightarrow$ **O**ffer (Server proposes IP) $\rightarrow$ **R**equest (Client accepts) $\rightarrow$ **A**cknowledge (Lease granted!).

### 3. CDN (Content Delivery Network)
Globally distributed **Edge Servers** caching static/media assets (`JS`, `CSS`, images, video) geographically close to users—cutting RTT latency and protecting Origin servers!
- **Pull CDN:** Edge fetches from Origin on first cache miss, then caches with TTL (e.g., Cloudflare/CloudFront).
- **Push CDN:** You explicitly upload static assets to Edge servers upfront.

---

## 🔍 End-to-End Trace: "What Happens When You Type `https://google.com`?"

```text
1. DNS Lookup: Browser/OS/ISP Resolver maps `google.com` ──► `142.250.x.x` (UDP Port 53).
   (On local LAN, ARP finds Default Gateway Router's MAC address if not cached).
2. TCP 3-Way Handshake: Client ◄── SYN / SYN-ACK / ACK ──► Google Server (Port 443).
3. TLS Handshake: Verify SSL Certificate (CA chain) + agree symmetric session keys.
4. HTTP Request: Browser sends `GET / HTTP/2` (encrypted over TLS).
5. Server / Load Balancer / CDN: Routes request -> generates HTML/JSON -> sends `200 OK`.
6. Browser Rendering: Parses HTML -> DOM, CSS -> CSSOM -> Render Tree -> Paint pixels!
```

---

## 🎯 Question Progression

1. **Foundation:** Walk through **Recursive** vs **Iterative** DNS queries and name `A`, `AAAA`, `CNAME`, and `MX` records.
2. **Core:** Deliver the full 6-step **"What happens when you type `google.com`"** explanation in under 90 seconds.
3. **Core:** How does a **CDN** speed up page loads and reduce origin server load (Pull vs Push)?

---

## 🏆 Mastery Criteria

- [ ] Trace DNS Root $\rightarrow$ TLD $\rightarrow$ Authoritative resolution and DORA DHCP flow.
- [ ] Explain the complete `google.com` browser-to-server-to-render pipeline smoothly.

---

## ➡️ Next Step

Move to **[Section 05: Network & Web Security](../05-Network-and-Web-Security/README.md)**!

