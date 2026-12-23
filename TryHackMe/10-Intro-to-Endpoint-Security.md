# Room 10: Intro to Endpoint Security (TryHackMe)

## 🎯 Objective
To understand the fundamentals of endpoint security monitoring, inspect core Windows processes, analyze endpoint logs, and investigate a simulated malware threat on a workstation.

## 🛠️ Tools & Concepts Covered
- **Core Processes & Sysinternals:** Identifying legitimate parent-child process relationships (wininit.exe -> services.exe) and inspecting processes/connections with Process Explorer and TCPView.
- **Endpoint Logging & Monitoring:** Locating Windows Event Logs (C:\Windows\System32\winevt\Logs), understanding Sysmon, and querying endpoint data via OSQuery (osqueryi) and Wazuh (EDR).
- **Endpoint Log Analysis:** Using baselining and event correlation to spot anomalies (unusual VPN logins, unauthorized apps, or abnormal file uploads).
- **Simulated Threat Investigation:** Investigating an infected workstation, collecting malicious artefacts, and remediating affected assets.

## 📝 Key Learnings
1. **Baselining & Anomaly Detection:** Establishing normal workstation behavior (working hours, approved apps, single-device logins) makes suspicious activities stand out immediately.
2. **Process & Log Triage:** Verifying parent processes and auditing .evtx logs or OSQuery outputs to detect hidden malware execution.
3. **Incident Correlation & Containment:** Connecting concurrent endpoint events to identify the full scope of a compromise and remediate infected hosts.

## ✅ Result
Successfully investigated a simulated endpoint security incident, extracted the hidden flag, and completed all practical tasks.
