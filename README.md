# Network Scanning and Security Auditing Using Nmap

A cybersecurity project demonstrating network discovery, port scanning, service/OS detection,
and vulnerability assessment using **Nmap** on a Kali Linux VM against a Metasploitable target.

## Objectives
- Discover active hosts on the network
- Identify open ports
- Detect running services and versions
- Identify operating systems
- Perform vulnerability assessment
- Generate a security audit report

## Tools Used
- Kali Linux
- Nmap
- VirtualBox / VMware
- Metasploitable (target VM)

## Methodology
1. Verify Nmap installation
2. Find local IP address
3. Discover live hosts
4. Scan open ports
5. Scan all 65,535 ports
6. Detect services and versions
7. Detect operating system
8. Run aggressive scan
9. Run vulnerability scan
10. Analyze results and prepare the audit report

## Linux / Nmap Commands Used

```bash
# 1. Check Nmap version
nmap --version

# 2. Find local IP address / network interface
ip a

# 3. Host discovery (ping scan) - find live hosts on the network
nmap -sn 192.168.1.252/24

# 4. Default port scan (top 1000 ports)
nmap 192.168.1.21

# 5. Scan all 65,535 TCP ports
nmap -p- 192.168.1.21

# 6. Service and version detection
nmap -sV 192.168.1.21

# 7. Operating system detection (requires root)
sudo nmap -O 192.168.1.21

# 8. Aggressive scan (OS detection + service detection + scripts + traceroute)
sudo nmap -A 192.168.1.21

# 9. Vulnerability scan using Nmap Scripting Engine (NSE)
sudo nmap --script vuln 192.168.1.21

# 10. TCP SYN (half-open) scan for security auditing
sudo nmap -sS 192.168.1.21

# Save full scan output to a report file
nmap -A 192.168.1.21 -oN scan_report.txt
```

> Replace `192.168.1.21` / `192.168.1.252/24` with your actual target IP or subnet.

## Results Summary
| Scan Type | Result |
|---|---|
| Host Discovery | Active devices found |
| Port Scan | Open ports detected |
| Service Detection | Running services identified |
| OS Detection | Operating system identified |
| Vulnerability Scan | Vulnerabilities found |

## Screenshots

| Step | Screenshot |
|---|---|
| 1. Nmap version | ![Nmap version](./screenshots/screenshot_01.png) |
| 2. IP address (`ip a`) | ![IP address](./screenshots/screenshot_02.png) |
| 3. Host discovery (`-sn`) | ![Host discovery](./screenshots/screenshot_03.png) |
| 4. Port scan | ![Port scan](./screenshots/screenshot_04.png) |
| 5. Scan all ports (`-p-`) | ![All ports scan](./screenshots/screenshot_05.png) |
| 6. Service detection (`-sV`) | ![Service detection](./screenshots/screenshot_06.jpeg) |
| 7. OS detection (`-O`) | ![OS detection](./screenshots/screenshot_07.png) |
| 8. Aggressive scan (`-A`) | ![Aggressive scan](./screenshots/screenshot_08.png) |
| 9. Vulnerability scan (`--script vuln`) | ![Vulnerability scan](./screenshots/screenshot_09.png) |
| 10. SYN scan (`-sS`) | ![SYN scan](./screenshots/screenshot_10.png) |
| 11. Final report output | ![Final report](./screenshots/screenshot_11.png) |

## Report
See [`Nmap_Project.pdf`](./Nmap_Project.pdf) for the full write-up, screenshots, and analysis.

## ⚠️ Disclaimer
Only scan networks and systems you own or have explicit written permission to test.
Unauthorized scanning may be illegal.

## Author
Ponthapalli Arun Kumar — [github.com/pontapallia-create](https://github.com/pontapallia-create)
