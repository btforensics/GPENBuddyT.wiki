```` 
```

Tactic	Technique	Procedures
Initial Access	T1133: External Remote Services	Vulnerability in the Citrix Application Delivery
Controller (CVE-2019-19781).
Persistence	T1574.002: Hijack Execution Flow: DLL Side-Loading	PowerSploit code injection through Invoke-DllInjection module.

Privilege Escalation	T1068: Exploitation for privilege
escalation	CVE-2017-0213 MS vulnerability to elevate privileges.
Defense Evasion	T1550: Use Alternate Authentication Material	Meterpreter PsExec Module Pass the hash (PTH).
	T1562.001: Impair Defenses: Disable or Modify Tools	Tools to disable endpoint security: 
GMER, Process Hacker, PCHunter, Revo Uninstaller
	T1070.004: File deletion*	Nefilim removes itself from the target systems after infection.

Commands to use:
del "C:\Windows\Temp\<ransomware_file>.exe" /s /f /q
Credential Access	T1003: OS Credential Dumping	Lazagne or Mimikatz to harvest/dump credentials.
	T1555: Credentials from Password Stores	Network Password Recovery by Nirsoft (NetPass) to extract passwords from browsers, emails, etc.
Discovery	T1082: System Information Discovery	Nefilim obtains Cryptographic Machine GUID by querying the value of Cryptographic Machine GUID.

Commands to use:
reg query HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Cryptography
	T1046: Network Service Scanning	NetScan to discover machines on the network. 
	T1018: Remote system discovery	Nefilim reads the hosts file to list other systems by IP addresses and hostnames on the network.

Commands to use:
type C:\Windows\System32\drivers\etc\hosts
more C:\Windows\System32\drivers\etc\hosts
	T1482: Domain Trust Discovery	AdFind and BloodHound/SharpHound to search for Active Directory setup attributes.
	T1083 - File and directory discovery*	Nefilim enumerates files before encrypting them.

Commands to use:
tree
find /i "berenstain" C:\Users\studentadmin\Documents\OperationBerenstain\*.txt
	T1049: System Network Connections Discovery	Mapping of admin shares.

Commands to use:
net use \\ad-srv\c$
	T1016: System Network Configuration Discovery	Internal Reconnaissance for System Owner/User/Group Discovery.

Commands to use:
whoami, ipconfig, hostname, net local group administrators
Lateral Movement	T1570: Lateral Tool Transfer	Nefilim operators utilize a set of batch files to copy the tools and the ransomware to network computers. 
	T1021.002: Remote Services: SMB/Windows Admin Shares	Nefilim operators utilize a set of batch files to remotely execute the tools and ransomware using PsExec or WMI to execute the commands. 
Collection	T1560.001: Archive Collected Data: Archive via Utility	7zip to archive the sensitive data.

Commands to use:
7za.exe a -mx win10a.zip C:\Users\studentadmin\Documents\OperationBerenstain
Command and Control	T1071: Application Layer Protocol	APTSimulator tool to simulate Cobalt strike beacon.
Exfiltration	T1567.002: Exfiltration Over Web Service: Exfiltration to Cloud Storage	Move the collected archived to the MEGASync folder to exfiltrate the data.
Impact	T1490: Inhibit System Recovery	Delete all volume shadow copies, Windows recovery features and backup catalog. 

Commands to use:
wmic shadowcopy delete
bcdedit /set {default} recoveryenabled No
bcdedit /set {default} bootstatuspolicy ignoreallfailures
wbadmin delete catalog -quiet
	T1486: Data Encrypted for Impact	Use a customized ransomware emulator (nefilim_emulate.exe) designed to mirror a ransomware’s characteristic and only encrypts a specific directory. 

Drops ransom note “NEFILIM-DECRYPT.txt”
Figure 2: MITRE Mapping of Nefilim Ransomware

```
````