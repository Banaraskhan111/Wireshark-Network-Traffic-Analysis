![Wireshark](https://img.shields.io/badge/Tool-Wireshark-blue?style=for-the-badge&logo=wireshark)
![Focus](https://img.shields.io/badge/Focus-Network_Traffic_Analysis-green?style=for-the-badge)
![Environment](https://img.shields.io/badge/Lab-VirtualBox-orange?style=for-the-badge&logo=virtualbox)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

# Network Traffic Analysis & Inspection using Wireshark

## 📌 Executive Summary
This project demonstrates packet-level network traffic analysis using Wireshark in a controlled lab environment. The primary objective was to inspect active network protocols (TCP, TLS v1.3, QUIC, DNS), profile DNS enforcement policies, and analyze high-volume media stream behavior.

---

## 🔑 Key Network Identifiers

* **Target Host IP**: `10.0.3.15` (Virtual Machine Client)
* **Primary DNS Resolver**: `1.1.1.3` (Cloudflare Family Security DNS)
* **Captured Protocols**: DNS, TCP, TLSv1.2, TLSv1.3, QUIC (UDP 443)

---

## 🔍 Detailed Findings & Artifacts

### 1. Traffic Overview & TLS 1.3 Handshake (`01_overview.png`)
* **Filter Applied**: Default Overview
* **Observation**: Verified standard TCP 3-Way Handshake (`SYN`, `SYN-ACK`, `ACK`) between local host `10.0.3.15` and Fastly CDN (`151.101.129.91`).
* **Security Context**: Encrypted communication initiated via TLSv1.3 with Server Name Indication (SNI) pointing to `ads.mozilla.org`.

### 2. DNS Policy Enforcement - SafeSearch Redirection (`02_dns_safesearch.png`)
* **Filter Applied**: `dns`
* **Observation**: DNS responses from server `1.1.1.3` for `www.google.com` and `www.google.com.pk` returned CNAME `forcesafesearch.google.com` resolving to `216.239.38.120`.
* **Security Impact**: Confirms active network-level content filtering and strict SafeSearch policy enforcement.

### 3. DNS Domain Discovery (`03_dns.png`)
* **Filter Applied**: `dns`
* **Observation**: Extracted active standard queries (`A` and `AAAA` records) for web services including `youtube.com`, `yt3.ggpht.com`, `fonts.googleapis.com`, and `mozilla.org`.

### 4. QUIC Streaming Traffic Profiling (`04_quic_udp_burst.png`)
* **Filter Applied**: `quic`
* **Observation**: Identified continuous high-volume 'QUIC Handshake' and data transport sessions (UDP Port 443) with packet payload lengths of `1294 bytes` directed towards Google edge servers (`142.251.x.x` / `74.125.x.x`).

### 5. Specific Host Flow Isolation (`05_Specific_Host_Traffic.png`)
* **Filter Applied**: `ip.addr == 10.0.3.15`
* **Observation**: Isolated all ingress/egress traffic associated with the primary lab workstation, tracking active TCP connections, window sizes, and socket session terminations (`FIN, ACK`).

---

## 🎯 Conclusion

1. **Policy Verification**: Verified active DNS CNAME redirection enforcement for search queries.
2. **Protocol Modernization**: Observed heavy adoption of QUIC over UDP for media streaming instead of legacy TCP/TLS.
3. **Network Health**: Communication sessions established cleanly without session hijacking or unauthorized cleartext data leaks.

---

## 👨‍💻 Author & Contact Info

**Banaras Khan**  
BS Computer Science | Cybersecurity & SOC Analyst Enthusiast

* **LinkedIn**: [linkedin.com/in/banaras-khan-8a9300326](https://www.linkedin.com/in/banaras-khan-8a9300326)
* **Email**: kbanaras6666@gmail.com
* **GitHub**: [github.com/Banaraskhan111](https://github.com/Banaraskhan111)
