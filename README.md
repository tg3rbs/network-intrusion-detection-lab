# Network Intrusion Detection Lab

## Overview

A hands-on cybersecurity homelab focused on network reconnaissance, packet analysis, intrusion detection, and custom IDS signature development. This project combines offensive and defensive security techniques within a controlled virtual network environment.

The primary objective was to detect TCP SYN scanning activity and optimize detection rules to reduce unnecessary alerts while maintaining detection capability.

## Technologies

- Kali Linux
- Ubuntu Server
- KVM / QEMU
- Nmap
- Wireshark
- Suricata 8.0.8
- Bash
- Nginx
- Docker / OWASP Juice Shop

## Lab Architecture

| Component | Configuration |
|---|---|
| Security workstation | Kali Linux |
| Target machine | Ubuntu Server |
| Virtualization | KVM / QEMU |
| Network interface | virbr0 |
| Virtual subnet | 192.168.122.0/24 |
| Security workstation IP | 192.168.122.1 |
| Target IP | 192.168.122.22 |
| Intrusion detection | Suricata |

## 1. Network Reconnaissance

Performed host discovery, TCP SYN scanning, and service enumeration using Nmap.

Identified the following exposed services:

| Port | Service |
|---|---|
| 22 | OpenSSH |
| 80 | Nginx |
| 3000 | OWASP Juice Shop |

Scan results are available in the `scans/` directory.

## 2. Network Packet Analysis

Captured network traffic using Wireshark on the virtual network bridge.

Analyzed TCP SYN packets, source and destination addresses, destination port variation, and reconnaissance traffic patterns.

![Wireshark SYN Scan](screenshots/01-wireshark-syn-scan.png)

## 3. Intrusion Detection

Installed and configured Suricata to monitor traffic on the virtual network interface.

Updated the default signature database and generated reconnaissance traffic to evaluate existing detection capabilities.

Suricata successfully identified suspicious scanning activity and Nmap-related HTTP signatures.

![Suricata Scan Detection](screenshots/02-suricata-scan-detection.png)

## 4. Custom Detection Engineering

Developed a custom Suricata signature to detect elevated TCP SYN packet activity directed toward the Ubuntu target.

### Version 1

Implemented
