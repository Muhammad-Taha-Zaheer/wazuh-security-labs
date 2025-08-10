# Wazuh Active Response – SSH Brute Force Detection

This lab demonstrates how to configure Wazuh’s Active Response feature to detect and automatically block SSH brute-force attacks. The setup uses a Wazuh agent on Ubuntu Server and Hydra from a Kali Linux machine to simulate the attack.

**Steps:**
1. **Start Wazuh Services** – Enable and start all required components:
   ###bash
   sudo systemctl enable wazuh-agent
   sudo systemctl start wazuh-agent
   sudo systemctl start wazuh-manager
   sudo systemctl start wazuh-indexer
   sudo systemctl start wazuh-dashboard

2. **Add Custom Rule for SSH Failures** – Edit `/var/ossec/etc/ossec.conf` to include a rule for detecting multiple failed SSH login attempts or firewall drop events.

3. **Configure Active Response** – In the same file, add:
   ###bash
   <active-response>
     <command>firewalldrop</command>
     <location>local</location>
     <rules_id>5715</rules_id>
   </active-response>
   This triggers a firewall block when the SSH brute-force rule is matched.

4. **Restart Wazuh Manager**:
   ###bash
   sudo systemctl restart wazuh-manager

5. **Verify Rules in Dashboard** – Open the Wazuh web UI and check that the custom rule and active response configuration are present.

6. **Simulate SSH Brute Force Attack** – From Kali Linux, run:
   ###bash
   hydra -l root -P passwords.txt ssh://<wazuh-ip>
   This sends multiple login attempts to trigger the rule.

7. **Observe Active Response** – Wazuh automatically runs `firewalldrop` to block the attacking IP address in the system firewall.

**Outcome:** Wazuh detected the brute-force attack in real time and automatically blocked the attacker’s IP, demonstrating effective automated threat mitigation.

