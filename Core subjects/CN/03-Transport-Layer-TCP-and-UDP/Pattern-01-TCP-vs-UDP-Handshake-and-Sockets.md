# Pattern 1: TCP vs. UDP, Handshake & Sockets

> Contrast reliable connection-oriented **TCP** against low-latency **UDP**, and trace the exact **3-Way Handshake** and **Socket** lifecycle.

---

## Core Technical Intuition

### 1. TCP vs. UDP
| Feature | **TCP** | **UDP** |
|---------|---------|---------|
| **Connection** | Connection-oriented (3-Way Handshake) | Connectionless (fire & forget) |
| **Reliability** | Guaranteed delivery, ACKs, retransmissions, in-order bytes | Best-effort (packets can drop or arrive out of order) |
| **Header Size** | 20–60 bytes | 8 bytes |
| **Flow & Congestion Control** | Yes | No |
| **Use Cases** | HTTP/HTTPS, SSH, DB connections, File transfer, Email | Live video/voice calls (Zoom), Gaming, DNS, HTTP/3 (QUIC) |

### 2. TCP 3-Way Handshake & 4-Way Termination
```text
3-WAY HANDSHAKE (Open):                  4-WAY TERMINATION (Close — Full-Duplex!):
Client                  Server           Client                  Server
  │── SYN (seq=x) ────────►│               │── FIN ─────────────────►│
  │◄─ SYN-ACK (ack=x+1) ───│               │◄─ ACK ──────────────────│
  │── ACK (ack=y+1) ──────►│               │◄─ FIN (Server done) ────│
  [ Connection ESTABLISHED ]               │── ACK (TIME_WAIT!) ────►│
```
- **Why 3-Way (not 2-Way)?** Both sides must verify **two-way** reachability AND sync initial sequence numbers (`ISN`).
- **Why 4-Way Close?** TCP is **full-duplex**—Client closing its write stream doesn't stop Server from finishing sending remaining data before sending its own `FIN`!

### 3. Ports & Socket Programming
- **Port Ranges:** **Well-known** `0–1023` (HTTP `80`, HTTPS `443`, SSH `22`, DNS `53`), **Registered** `1024–49151` (Postgres `5432`, MySQL `3306`, Redis `6379`), **Dynamic/Ephemeral** `49152–65535`.
- **Socket Flow:** `Socket = (IP, Port)`. Server: `socket() -> bind() -> listen() -> accept()` (blocks until client `connect()`s), then `read()/write()`.

---

## 🎯 Question Progression

1. **Foundation:** Compare TCP vs UDP and give 3 real-world apps for each.
2. **Core:** Why is TCP connection setup a **3-Way** handshake, while teardown is a **4-Way** handshake?
3. **Core:** What is `TIME_WAIT` at the end of TCP termination, and why does a server need it? *(Ensures the final `ACK` wasn't lost and prevents delayed stray packets from corrupting a reused port).*

---

## 🏆 Mastery Criteria

- [ ] Trace TCP 3-Way Handshake and 4-Way Termination with flags (`SYN`, `ACK`, `FIN`).
- [ ] Recall standard port numbers (`22`, `53`, `80`, `443`, `3306`, `5432`) and port ranges.

---

## ➡️ Next Step

Move to **[Pattern 02: Flow Control & Congestion Control](./Pattern-02-Flow-Control-and-Congestion-Control.md)**!

