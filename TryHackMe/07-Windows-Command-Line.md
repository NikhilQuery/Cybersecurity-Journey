# Room 7: Windows Command Line (TryHackMe)

## 🎯 Objective
To master essential Windows Command Prompt (cmd.exe) commands for system enumeration, network diagnostics, file navigation, and active process management.

## 🛠️ Commands & Concepts Covered
- **System Information (systeminfo & ver):** Retrieving OS version, hostname (WINSRV2022-CORE), hardware specs, and installed device drivers (driverquery).
- **Network Enumeration (ipconfig /all & netstat -abon):** Checking MAC addresses, active connections, listening ports, and associated services (RpcSs on port 135, TermService on port 3389).
- **File & Directory Operations (cd, dir, type, more):** Navigating directories, locating hidden files (C:\Treasure\Hunt), reading file contents, and paginating long outputs.
- **Process & Power Management (tasklist, taskkill, shutdown):** Filtering running tasks (tasklist /FI), terminating processes by PID (taskkill /PID), and managing system restarts/shutdowns (/r, /s, /a).

## 📝 Key Learnings
1. **Endpoint Triage via CLI:** Using systeminfo and netstat -abon to rapidly inspect a Windows host's configuration and active listening ports without a GUI.
2. **Malicious Process Hunting:** Filtering running processes with tasklist and terminating suspicious executables using taskkill /PID during incident containment.
3. **CLI Efficiency:** Piping long outputs through more and using wildcards (*) to search and manage files quickly on compromised systems.

## ✅ Result
Successfully executed Windows CLI enumeration commands, extracted the hidden flag from C:\Treasure\Hunt, and completed all practical tasks.
