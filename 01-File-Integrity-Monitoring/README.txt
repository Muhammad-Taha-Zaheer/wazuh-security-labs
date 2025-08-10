# Wazuh File Integrity Monitoring (FIM) Lab

## 📌 Overview
This lab demonstrates how to enable and configure **File Integrity Monitoring (FIM)** in Wazuh to detect unauthorized changes to critical system files and directories. By monitoring file modifications, creations, and deletions, FIM provides early detection of tampering or suspicious activity.

---

## 🛠 Tools & Environment
- **Platform:** Ubuntu Server (Wazuh Agent)
- **SIEM:** Wazuh Manager Virtual Machine
- **Services:** Wazuh Agent, Manager, Indexer, Dashboard

---

## 🎯 Objectives
1. Enable and configure the Wazuh FIM module.
2. Monitor critical directories for changes.
3. Simulate a file change and view alerts in the Wazuh dashboard.

---

## ⚙️ Steps Performed

### 1. Start Wazuh Services
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent
sudo systemctl start wazuh-manager
sudo systemctl start wazuh-indexer
sudo systemctl start wazuh-dashboard

### 2. Edit /var/ossec/etc/ossec.conf:
<logall>yes</logall>
<logall_json>yes</logall_json>

### 3.Enable File Integrity Monitoring – In /var/ossec/etc/ossec.conf, add:
<syscheck>
  <enabled>yes</enabled>
  <directories check_all="yes">/etc,/bin,/sbin,/usr,/root</directories>
  <frequency>3600</frequency>
</syscheck>

### 4. Restart Services to Apply Changes:
    ###bash
    sudo systemctl restart wazuh-agent
    sudo systemctl restart wazuh-manager

### 5. Simulate a File Change – Create a test file in a monitored directory:
    ###bash
    sudo touch /root/testfile.txt

### 6.View Alerts – Log into the Wazuh Dashboard, go to Integrity Monitoring or Security Events, and confirm the detection of the new file.

Outcome: Wazuh successfully detected the creation of a new file in a monitored directory, demonstrating real-time file integrity monitoring capabilities.