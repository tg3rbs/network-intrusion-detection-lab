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

Implemented a detection filter that tracks TCP SYN
packets by source IP, using a threshold of 20
packets within 5 seconds.

- Signature ID: 1000001
- Revision: 1
- Detection method: detection_filter
- Limitation: repeated alerts after the threshold
  is exceeded.

[Version 1 rule](rules/local-v1.rules) |
[Alert evidence](evidence/v1-alert-sample.txt)

### Version 2

Optimized the signature by replacing the detection
filter with threshold-based alert rate limiting.

- Signature ID: 1000001
- Revision: 2
- Threshold type: both
- Tracking: source IP
- Threshold: 20 packets within 5 seconds
- Classification: attempted-recon

This modification limits repetitive alerts while
preserving detection of elevated TCP SYN activity.

[Optimized rule](rules/local.rules) |
[Alert evidence](evidence/v2-alert-sample.txt)

## 5. Validation and Results

Both signature revisions successfully detected
reconnaissance traffic generated within the lab.

| Metric | Version 1 | Version 2 |
|---|---|---|
| SYN scan detection | Successful | Successful |
| Alert rate limiting | No | Yes |
| Classification | Unclassified | Attempted Information Leak |
| Alert priority | 3 | 2 |

The recorded evidence demonstrates repeated alerts
under the initial rule and a single recorded alert
sample under the optimized rule.

![Optimized Rule Validation](screenshots/03-optimized-rule-validation.png)

## 6. Lessons Learned

- Network reconnaissance generates identifiable
  TCP traffic patterns.
- Packet analysis supports IDS signature development.
- Threshold-based alerting reduces repetitive alerts.
- Alert classification improves security event triage.
- Detection rules require validation against both
  malicious and legitimate traffic.

## 7. Future Improvements

- Establish a normal network traffic baseline.
- Measure false-positive rates and detection accuracy.
- Automate alert analysis using Python.
- Integrate centralized logging and monitoring.

## Disclaimer

All security testing was conducted against authorized
systems within a controlled virtual homelab.
