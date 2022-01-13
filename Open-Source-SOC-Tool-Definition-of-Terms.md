Definition of Terms of Open-Source SOC Tools. 

By studying Nefilim ransomware through cyber threat intelligence, all of its TTPs and behavior have been extracted. The table below shows the mapping of Nefilim’s TTPs to MITRE (ATT&CK content version 10.1) and the high-level plan that will be used for the Adversary Emulation. 

**Sysmon.** Provides detailed information about process creations, network connections, registry events, and changes to file creation time.
**Wazuh.** Monitors in real-time the Windows event logs, IIS logs (Web, FTP, SMTP), or any other logs present in the system.
**Winlogbeat.** In-charge of shipping Windows event logs which includes Application, System, Security, Forwarded Events, PowerShell, and Sysmon logs to Security Onion. 
**Osquery.** Allows the user to write SQL queries to retrieve OS information such as processes, network connections, files, and hardware events, etc. 
**Suricata.** Rule-based intrusion detection system which generates alerts based on network data. 
**Zeek.** Captures metadata about the network activity which can be analyzed to understand if it presents malicious behavior. 



This guide is created by Buddy Tancio in reference to the GPEN GOLD research paper **"Adversary Emulation: Nefilim Ransomware vs. Security Onion"**
