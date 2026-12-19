# Network Security Lab Notes (Labs 1–6)

Port scanning, packet analysis, reconnaissance, NSE scripts, ARP spoofing, aur TCP SYN flood ka practical manual — SOC Analyst perspective ke saath.

- **Platform:** Kali Linux VM (`eth0`, IP: `10.0.2.15`, Gateway: `10.0.2.2` on VirtualBox NAT)
- **External Target (Labs 1–4):** `scanme.nmap.org` (`45.33.32.156`)
- **Tools:** `nmap`, Wireshark, `nc` (Netcat), `telnet`, `arpspoof`, `hping3`, `sysctl`, `ss`
- **Disclaimer:** Sirf apne lab environment ya authorized targets (jaise `scanme.nmap.org`) par hi test karein.

| Lab | Topic | Key Tools / Filters |
| :--- | :--- | :--- |
| Lab 1 | TCP Handshake Analysis (`-sT` vs `-sS`) | `nmap`, `tcp.port == 80 \|\| tcp.port == 9999` |
| Lab 2 | Advanced Port Scanning (NULL, FIN, XMAS, UDP) | `nmap`, `tcp.flags == 0x000`, `icmp.type == 3 && icmp.code == 3` |
| Lab 3 | Reconnaissance, Banner Grabbing & OS Fingerprinting | `nmap -sV -sC -O`, `nc`, `telnet` |
| Lab 4 | Vulnerability Scanning & NSE | `nmap --script`, `-Pn`, `-T4` |
| Lab 5 | Sniffing, ARP Spoofing & MitM Basics | `arpspoof`, `sysctl`, Wireshark `arp` |
| Lab 6 | Denial of Service: TCP SYN Flood | `hping3`, `ss`, `tcp.flags.syn == 1 && tcp.flags.ack == 0` |

---

## Lab 1: TCP Handshake Analysis (`-sT` vs `-sS`)

### Objective
TCP Connect scan (`-sT`) aur SYN Stealth scan (`-sS`) ke packet flows aur handshake differences ko Wireshark mein verify karna.

### Commands
```bash
nmap -sT -p 80,9999 scanme.nmap.org
sudo nmap -sS -p 80,9999 scanme.nmap.org
