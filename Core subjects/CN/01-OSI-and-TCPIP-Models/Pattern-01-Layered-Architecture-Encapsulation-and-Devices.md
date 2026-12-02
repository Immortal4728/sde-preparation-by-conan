# Pattern 1: Layered Architecture, Encapsulation & Devices

> Trace how an HTTP message gets wrapped in headers layer-by-layer (**Encapsulation**) on the sender and unwrapped (**Decapsulation**) on the receiver.

---

## Core Technical Intuition — OSI 7 Layers vs. TCP/IP 4 Layers

| OSI Layer | Name | PDU (Data Unit) | Key Protocols / Hardware | TCP/IP Layer |
|:---------:|------|-----------------|--------------------------|--------------|
| **7** | **Application** | Data / Message | HTTP, HTTPS, DNS, FTP, SMTP, DHCP | **Application** |
| **6** | **Presentation** | Data | TLS/SSL Encryption, JSON/GZIP encoding | **Application** |
| **5** | **Session** | Data | Session tokens, RPC, NetBIOS | **Application** |
| **4** | **Transport** | **Segment** (TCP) / **Datagram** (UDP) | TCP, UDP (Ports) | **Transport** |
| **3** | **Network** | **Packet** | IP, ICMP, ARP, OSPF, **Router** | **Internet** |
| **2** | **Data Link** | **Frame** | Ethernet, Wi-Fi, MAC Address, **Switch** | **Network Access** |
| **1** | **Physical** | **Bits** (`0/1`) | Fiber, Copper, Wi-Fi radio, **Hub / Repeater** | **Network Access** |

```text
ENCAPSULATION (Sender: Top -> Down)        DECAPSULATION (Receiver: Bottom -> Up)
  [ HTTP Data ]                               [ HTTP Data ]
  [ TCP Hdr | Data ]                          [ TCP Hdr | Data ]
  [ IP Hdr | TCP | Data ]                     [ IP Hdr | TCP | Data ]
  [ MAC Hdr | IP | TCP | Data | FCS ] ──► Bits ──► [ MAC Hdr | IP | TCP | Data | FCS ]
```

### Hub vs. Switch vs. Router (Collision & Broadcast Domains)
| Device | OSI Layer | Address Used | Collision Domains | Broadcast Domains |
|--------|:---------:|--------------|:-----------------:|:-----------------:|
| **Hub** | Layer 1 | None (broadcasts bits to ALL ports!) | **1 shared** (collisions!) | **1** |
| **Switch** | Layer 2 | **MAC Address** (CAM table) | **1 per port** (eliminates collisions!) | **1 shared** (broadcasts ARP to all ports) |
| **Router** | Layer 3 | **IP Address** (Routing table) | **1 per port** | **1 per port** (stops Layer-2 broadcasts!) |

---

## 🎯 Question Progression

1. **Foundation:** Name all 7 OSI layers in order, their PDU names, and one protocol at each layer.
2. **Foundation:** How do the 7 OSI layers map to the 4 TCP/IP layers?
3. **Core:** Contrast **Hub**, **Switch**, and **Router** using Collision Domains and Broadcast Domains.
4. **Interview Hidden:** Why do **MAC addresses** stay hop-to-hop (changing at every router) while **Source/Dest IP addresses** stay end-to-end (ignoring NAT)?
   - *Hint:* Layer 2 (MAC) handles local link delivery on one LAN segment; Layer 3 (IP) handles global end-to-end routing across networks!

---

## 🏆 Mastery Criteria

- [ ] Recite all 7 OSI layers, PDUs, and key protocols effortlessly.
- [ ] Explain Encapsulation/Decapsulation and Hub vs Switch vs Router cleanly.

---

## ➡️ Next Step

Move to **[Section 02: Network Layer & IP Routing](../02-Network-Layer-and-IP-Routing/README.md)**!

