# Pattern 1: IPv4, IPv6, Subnetting & CIDR

> Master binary subnetting math and understand why IPv6 was invented.

---

## Core Technical Intuition

### 1. IPv4 vs. IPv6
| Feature | **IPv4** | **IPv6** |
|---------|----------|----------|
| **Size & Format** | 32 bits (`192.168.1.1`) — ~4.3B addresses | 128 bits (`2001:0db8::1`) — $3.4 \times 10^{38}$ addresses |
| **NAT Needed?** | **Yes** (ran out of public IPs!) | **No** (every device can have a global IP!) |
| **Header** | Variable (20–60 bytes) + checksum | Fixed 40 bytes, **no** header checksum (faster router forwarding!) |

### 2. Legacy IPv4 Classes vs. CIDR (Classless Inter-Domain Routing)
- **Class A:** `1.0.0.0 – 126.x.x.x` (`/8`) | **Class B:** `128.0.0.0 – 191.x.x.x` (`/16`) | **Class C:** `192.0.0.0 – 223.x.x.x` (`/24`) | *(Loopback: `127.0.0.1`)*
- **Private IP Ranges (RFC 1918 — Not routable on public internet!):**
  - `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`
- **CIDR (`/N`):** `N` bits = Network prefix; `32 - N` bits = Host bits.
  - **Total IPs** $= 2^{(32 - N)}$
  - **Usable Hosts** $= 2^{(32 - N)} - 2$ *(Subtract 1 for Network Address [all 0s] and 1 for Broadcast Address [all 1s])*.

---

## 🔍 Step-by-Step Subnetting Trace: `192.168.1.75 /26`

1. **Prefix `/26`:** Network bits = `26`, Host bits = `32 - 26 = 6`.
2. **Subnet Mask:** `255.255.255.192` *(last octet: `11000000` = $128 + 64 = 192$)*.
3. **Block Size:** $2^6 = 64$ IPs per subnet (`0..63`, `64..127`, `128..191`, `192..255`).
4. **Since `75` falls in `64..127`:**
   - **Network Address:** `192.168.1.64`
   - **Broadcast Address:** `192.168.1.127`
   - **Usable Host Range:** `192.168.1.65` to `192.168.1.126` ($64 - 2 = 62$ hosts!).

---

## 🎯 Question Progression

1. **Foundation:** Contrast IPv4 vs IPv6 (address size, header, NAT elimination).
2. **Core:** For `10.20.30.140 /28`, find the Subnet Mask, Network Address, Broadcast Address, and Usable Host Count. *(Mask: `.240`, Block: `16`, Net: `.128`, Bcast: `.143`, Usable: `14`)*.
3. **Core:** Why did **CIDR** replace rigid Class A/B/C addressing? *(Eliminated massive IP waste—e.g. a company needing 500 IPs doesn't waste a whole 65,534-IP Class B!).*

---

## 🏆 Mastery Criteria

- [ ] Compute Network Address, Broadcast Address, Subnet Mask, and Usable Hosts for any `/N` CIDR block in < 30 seconds.
- [ ] Explain Private IPs and IPv4 vs IPv6 differences cleanly.

---

## ➡️ Next Step

Move to **[Pattern 02: NAT, ARP, ICMP & Routing Protocols](./Pattern-02-NAT-ARP-ICMP-and-Routing-Protocols.md)**!

