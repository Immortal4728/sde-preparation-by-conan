# Pattern 1: Encryption, TLS Handshake, Firewalls & VPN

> Understand why HTTPS uses **Asymmetric** crypto (RSA/ECDH) *only* during the handshake, then switches to **Symmetric** crypto (AES) for speed!

---

## Core Technical Intuition

### 1. Symmetric vs. Asymmetric Encryption
- **Symmetric (AES):** **Same secret key** encrypts & decrypts. Blazing fast, **but** how do two strangers share that key safely over the internet?
- **Asymmetric (RSA / ECC):** **Public Key** (shared openly, encrypts/verifies) + **Private Key** (kept secret, decrypts/signs). Solves key exchange & identity verification, **but** ~1000× slower!
- **Diffie-Hellman / ECDHE:** Mathematical key-exchange allowing two parties to derive an identical shared secret over a public channel without ever transmitting it directly!

### 2. How HTTPS (SSL/TLS 1.3 Handshake) Works
```text
Client                                                    Server
  │── ClientHello (TLS versions, Ciphers, KeyShare) ──────►│
  │◄─ ServerHello + Certificate (Public Key + CA Sig) ─────│
  │   (Client verifies Certificate against trusted CAs!)   │
  │◄══════════ Both derive same Symmetric Session Key ═════►│
  │═══════════ Encrypted HTTP via AES-GCM (Fast!) ════════►│
```

### 3. Firewalls & VPNs
- **Firewalls:** **Stateless Packet Filtering** (checks IP/Port rules per packet), **Stateful Inspection** (tracks active TCP connections), **Proxy / WAF** (inspects HTTP payloads at Layer 7).
- **VPN (Virtual Private Network):** Creates an encrypted tunnel over the public internet (e.g., **IPSec** at Layer 3 or WireGuard/OpenVPN) masking IP and securing LAN-to-LAN or remote traffic.

---

## 🎯 Question Progression

1. **Foundation:** Why does HTTPS use **both** Asymmetric and Symmetric encryption instead of just RSA for all traffic?
2. **Core:** Trace the **TLS Handshake** and explain how the browser knows a server's certificate isn't fake (**Certificate Authority chain of trust**).
3. **Core:** Contrast Stateless Packet Filtering vs Stateful Firewall vs WAF.

---

## 🏆 Mastery Criteria

- [ ] Explain AES vs RSA vs Diffie-Hellman and why TLS combines both.
- [ ] Trace the TLS Handshake and CA certificate verification clearly.

---

## ➡️ Next Step

Move to **[Pattern 02: Web Attacks, Auth & CORS](./Pattern-02-Web-Attacks-Auth-and-CORS.md)**!

