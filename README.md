<div align="center">

<!-- Animated Typing Effect Banner -->
<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=24&pause=1000&color=00F7FF&center=true&vCenter=true&width=700&lines=Wireshark+Packet+Analysis+%26+SOC+Triage;Live+Traffic+Inspection+%7C+Attack+Detection;From+TCP+Handshakes+to+DNS+Spoofing;Built+for+L1+SOC+Analyst+Interviews" alt="Typing SVG" />

<p>
  <strong>Hands-on Wireshark practical manual covering network reconnaissance, MitM, DoS, and DNS spoofing — documented from an L1 SOC Analyst perspective.</strong>
</p>

<img src="https://img.shields.io/badge/Platform-Kali%20Linux%20(VirtualBox)-blue?style=for-the-badge&logo=kalilinux" />
<img src="https://img.shields.io/badge/Tool-Wireshark%20%7C%20tshark%20%7C%20tcpdump-1679A7?style=for-the-badge&logo=wireshark" />
<img src="https://img.shields.io/badge/Focus-SOC%20Triage%20%26%20Packet%20Forensics-00C853?style=for-the-badge" />

</div>

---

## 🎯 About This Repository

Ye repository sirf basic commands ki list nahi hai—ye **Wireshark packet-level investigation** ka practical playbook hai. Har practical mein:
- **Normal vs. Malicious Traffic** ko compare kiya gaya hai.
- **Display Filters** ka use karke noise hataya gaya hai aur suspicious packets isolate kiye gaye hain.
- **SOC Detection & Remediation** note kiya gaya hai taaki real-world incident triage aur HR/L1 interviews mein direct kaam aaye.

> **Environment:** Kali Linux VM (`eth0`: `10.0.2.15`, Gateway: `10.0.2.2` on VirtualBox NAT, Loopback `lo`: `127.0.0.1`)  
> **Disclaimer:** Saare captures sirf isolated lab VMs ya authorized targets (jaise `scanme.nmap.org`) par hi perform kiye gaye hain.

---

## 🔍 Wireshark Practical Coverage

| Attack / Scenario | Wireshark Filter / Focus | Key Forensic Indicator |
| :--- | :--- | :--- |
| **TCP Handshake (`-sT` vs `-sS`)** | `tcp.port == 80 \|\| tcp.port == 9999` | Full 3-way handshake vs. `SYN` → `SYN-ACK` → `RST` |
| **Stealth & UDP Scanning** | `tcp.flags == 0x000`, `icmp.type == 3 && icmp.code == 3` | NULL/FIN/XMAS flags & ICMP Port Unreachable |
| **Banner Grabbing & OS Fingerprint** | `tcp.flags.syn == 1`, `Follow TCP Stream` | Service version leaks, TTL & Window Size clues |
| **NSE Vulnerability Scanning** | `http`, `tcp.analysis.flags` | Burst probe patterns & automated request signatures |
| **ARP Spoofing & MitM** | `arp` | Duplicate ARP replies & IP-to-MAC mapping changes |
| **TCP SYN Flood (DoS)** | `tcp.flags.syn == 1 && tcp.flags.ack == 0` | High-rate half-open `SYN` bursts without `ACK` |
| **DNS Spoofing & Redirection** | `dns.qry.name == "testlab.local"`, `dns.flags.response == 1` | Matching Transaction ID (`0x84f9`), `TTL: 0`, HTTP `200 OK` redirect |

---

## 🛠️ Essential Wireshark & CLI Workflow

<details>
<summary><b>⚡ Click to expand: Quick Display Filters Cheatsheet</b></summary>

```text
# Isolate DNS queries & forged responses
dns.flags.response == 1
dns.qry.name == "testlab.local"

# Detect potential TCP SYN Flood
tcp.flags.syn == 1 && tcp.flags.ack == 0

# Find ARP Spoofing / Duplicate MACs
arp.duplicate-address-detected

# Follow unencrypted HTTP / credential streams
http.request.method == "POST"
http.request.method == "GET"
