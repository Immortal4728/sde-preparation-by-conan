# 🎯 CN Interview Quick Reference Card

- **OSI (PDUs):** Physical (Bits), Data Link (Frame / Switch / MAC), Network (Packet / Router / IP), Transport (Segment/Datagram / TCP/UDP), Session, Presentation (TLS), Application (HTTP/DNS).
- **Subnetting:** Usable hosts $= 2^{32 - N} - 2$. Private IPs: `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`.
- **TCP:** 3-way open (`SYN`, `SYN-ACK`, `ACK`), 4-way close (full-duplex + `TIME_WAIT`). Flow control = `rwnd`; Congestion = Slow Start (`x2`) + AIMD (`+1`, `/2` on 3 dup ACKs).
- **Web:** HTTP/2 = TCP multiplexing; HTTP/3 = QUIC/UDP (fixes TCP HoL blocking). `PUT/DELETE` idempotent, `POST` not.
- **Security:** TLS uses Asymmetric (cert/key exchange) $\rightarrow$ Symmetric AES (data). SQLi $\rightarrow$ Prepared Statements; XSS $\rightarrow$ Escaping + `HttpOnly`; CSRF $\rightarrow$ Token + `SameSite`. JWT = signed, NOT encrypted!

