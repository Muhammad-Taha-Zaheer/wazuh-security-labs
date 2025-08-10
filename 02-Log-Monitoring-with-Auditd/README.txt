# Wazuh Log Monitoring with Auditd

This lab demonstrates integrating auditd (Linux Audit Daemon) with Wazuh SIEM to monitor and analyze system activities in real time, providing deeper visibility into file changes, command executions, and privileged user actions. The environment uses Ubuntu Server running Wazuh with auditd installed.

**Steps:**

1. **Install auditd** – On the Wazuh VM:
   ###bash
   sudo apt install auditd -y

Audit logs are stored in `/var/log/audit/audit.log`.

2. **Configure Wazuh for Auditd Logs** – Edit `/var/ossec/etc/ossec.conf` to point Wazuh to auditd logs and enable matching against audit keys.

3. **Add Custom Audit Rules** – Use `auditctl` to monitor sensitive operations:
   ###bash
   auditctl -w /etc/passwd -p wa -k passwd_changes
   auditctl -a always,exit -F arch=b64 -S execve -k command_exec
   auditctl -a exit,always -F euid=0 -F arch=b64 -S execute -k audit-wazuh-c
   auditctl -a exit,always -F euid=0 -F arch=b32 -S execute -k audit-wazuh-c
These track changes to `/etc/passwd`, all executed commands, and root-level command executions.

4. **Install net-tools for Network Auditing**:
   ###bash
   sudo apt install net-tools
   netstat
This simulates network activity for audit logging.

5. **Simulate Activity & Analyze Logs** – Perform file edits, run commands, and network operations, then inspect `/var/log/audit/audit.log` to confirm events are logged.

6. **View in Wazuh Dashboard** – Navigate to the Security Events section to see correlated auditd logs.

**Outcome:** Wazuh successfully processed and displayed auditd logs for monitored activities, enhancing visibility into sensitive system events.
