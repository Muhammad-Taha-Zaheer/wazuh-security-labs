# wazuh-security-labs
Hands-on labs for Wazuh SIEM – File Integrity Monitoring, Log Monitoring with Auditd, and SSH Brute Force Detection.

## 📌 Overview
This repository contains hands-on security monitoring and incident response labs performed using **Wazuh SIEM**.  
Each lab focuses on a specific security use case — from detecting file changes to blocking brute-force attacks and identifying system vulnerabilities.

---

## 🔍 Labs Included

1. **File Integrity Monitoring (FIM)**
   - Monitors critical system directories for unauthorized file changes.
   - [View Lab](./01-File-Integrity-Monitoring)

2. **Log Monitoring with Auditd**
   - Tracks sensitive operations such as `/etc/passwd` edits, command executions, and root activity.
   - [View Lab](./02-Log-Monitoring-with-Auditd)

3. **SSH Brute Force Detection with Active Response**
   - Detects SSH brute-force attacks and automatically blocks the attacker’s IP using Wazuh’s Active Response feature.
   - [View Lab](./03-SSH-Brute-Force-Detection)

4. **Vulnerability Detection**
   - Uses Wazuh’s Vulnerability Detector module to scan endpoints for known CVEs using NVD and OVAL feeds.
   - [View Lab](./04-Vulnerability-Detection)

---

## 🛠 Tools Used
- **Wazuh SIEM** (Manager, Agent, Dashboard, Indexer)
- **Auditd** (Linux Audit Daemon)
- **Hydra** (for SSH brute-force simulation)
- **Ubuntu Server**
- **Kali Linux**
- **National Vulnerability Database (NVD)**
- **OVAL Feeds**

---

## 📂 Repository Structure
wazuh-security-labs/
├── 01-File-Integrity-Monitoring/
│ ├── FIM-Lab.pdf
│ ├── README.md
├── 02-Log-Monitoring-with-Auditd/
│ ├── Auditd-Lab.pdf
│ ├── README.md
├── 03-SSH-Brute-Force-Detection/
│ ├── SSH-Brute-Force-Lab.pdf
│ ├── README.md
├── 04-Vulnerability-Detection/
│ ├── Vulnerability-Detection-Lab.pdf
│ ├── README.md
└── README.md

## 👨‍💻 Author
**Taha Zaheer**  
