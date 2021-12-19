## 4.1. Initial Access
**T1190: Exploit Public-Facing Application.** Nefilim operators exploit public-facing applications for initial access. In many cases, they use the CVE-2019-19781 Remote Code Execution vulnerability of Citrix Application Delivery Controllers (ADC) and gateway devices. The "cve-2019-19781_scanner.py" by [TrustedSec](https://github.com/trustedsec/cve-2019-19781) was used for the emulation. 

The following commands was executed: 

`*./cve-2019-19781_scanner.py 192.168.1.1/24 443*`

![](https://github.com/btforensics/GPENBuddyT/blob/main/wiki_images/CVE-2019-09781.png)

## 4.2 Persistence
**T1574.002: Hijack Execution Flow:** DLL Side-Loading. Nefilim operators have been seen to use DLL injection techniques. To emulate this, a malicious DLL “fsociety.dll” with “meterpreter/reverse_tcp” payload was crafted using MSFvenom, and then PowerSploit “Invoke-DllInjection.ps1” function was employed to perform DLL injection to explorer.exe (PID 5800). Once injected, it would connect to the attacker machine (192.168.1.30) listening via “multi/handler” in Metasploit, which in turn would establish a “meterpreter reverse_tcp” shell. 