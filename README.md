# 🛡️ TCP RST-ACK Flood: Incident Detection & Analysis

> A packet-level forensic investigation of a TCP RST-ACK flood, performed in a home SOC lab using Wireshark and Kali Linux.

![Role](https://img.shields.io/badge/Role-Junior%20SOC%20Analyst-blue)
![Tool](https://img.shields.io/badge/Tool-Wireshark-1679A7)
![Platform](https://img.shields.io/badge/Platform-Kali%20Linux-557C94)
![Status](https://img.shields.io/badge/Status-Mitigated-success)

📄 **[Read the full incident report (PDF)](./cyber-incident-attack-report.pdf)**

---

## 📌 Overview

During a baseline capture on `eth0`, I noticed an unusually dense burst of TCP reset packets. I analysed the traffic at packet level, identified the indicators of compromise, and documented defensive controls a SOC team could deploy in production.

**Simple way to understand it:** a `[RST, ACK]` packet is a host saying *"I have no such connection, go away."* Seeing hundreds of them in a fraction of a second, aimed at sequential ports, means an automated tool is behind it, not a human.

## 🧪 Lab Environment

| Item | Detail |
|---|---|
| Victim / monitoring host | Kali Linux VM (`10.0.2.15`) |
| Source | Virtual gateway (`192.168.1.1`) |
| Interface | `eth0` (VirtualBox) |
| Port analysed | TCP 80 → ephemeral ports |
| Tools | Wireshark 4.x, VirtualBox |

## 🔍 Key Findings (IoCs)

- **High-density `[RST, ACK]` burst** from source port 80 toward the host.
- **Sequential destination ports** (e.g. 11553 → 11535), which indicates systematic, automated behaviour.
- **Microsecond-level timing:** six packets (83040–83045) logged at the same timestamp `2841.7741730`, which is not possible for human-generated traffic.
- **Return to baseline:** normal ARP traffic resumed right after the burst.

## 🛠️ Mitigations Documented

1. **Stateful firewall filtering** (iptables/UFW): rate-limit inbound RST packets.
2. **TCP keepalive & timeout tuning** at the kernel level.
3. **IDS signature (Snort):** alert on more than 100 RST packets per second from one source.

Example iptables rule:

```bash
sudo iptables -A INPUT -p tcp --tcp-flags SYN,ACK,FIN,RST RST \
  -m limit --limit 5/sec --limit-burst 10 -j ACCEPT
sudo iptables -A INPUT -p tcp --tcp-flags SYN,ACK,FIN,RST RST -j DROP
```

## 🎯 Skills Demonstrated

- Network traffic analysis & packet inspection (Wireshark)
- TCP/IP flag analysis (RST, ACK, SYN)
- Identifying IoCs and automated traffic patterns
- Incident documentation and reporting
- Firewall hardening (iptables) and IDS rule writing (Snort)
- Linux and virtualised lab setup

## 📂 Repository Structure

```
├── README.md
├── cyber-incident-attack-report.pdf
└── screenshots/
    ├── packet-capture-1.png
    └── packet-capture-2.png
```

## 👤 Author

**Waqas Gul**: Aspiring SOC Analyst
🔗 [LinkedIn](#) · 📧 your-email@example.com

---
*This project was performed in an isolated home lab for learning purposes.*
