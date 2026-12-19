# Room 6: Windows Fundamentals 2 (TryHackMe)

## 🎯 Objective
To explore core Windows administrative, diagnostic, and configuration utilities used for system troubleshooting, persistence checks, and security auditing.

## 🛠️ Tools & Components Covered
- **System Configuration (msconfig):** Inspecting startup services, boot options, and launching diagnostic tools (control.exe, UserAccountControlSettings.exe).
- **Computer Management (compmgmt.msc):** Auditing scheduled tasks (npcapwatchdog in Task Scheduler) and identifying hidden network shared folders (sh4r3dF0Ld3r).
- **System Information & Resource Monitoring (msinfo32.exe & resmon.exe):** Reviewing hardware/system details, environment variables (ComSpec), and real-time CPU, memory, and network activity.
- **Command Prompt & Registry (cmd.exe & regedt32.exe):** Running network diagnostics (ipconfig /all) and understanding the Windows Registry structure.

## 📝 Key Learnings
1. **Lateral Movement Checks:** Auditing Task Scheduler and Shared Folders helps SOC analysts spot malicious scheduled tasks and unauthorized network shares.
2. **Network Triage:** Using Resource Monitor and ipconfig /all to quickly inspect active network connections and system configurations during an incident.
3. **Built-in Utilities:** Launching core Windows security and configuration tools directly via executable commands (msconfig, compmgmt.msc, regedt32.exe).

## ✅ Result
Successfully used Windows administrative and monitoring utilities, uncovered hidden shares and scheduled tasks, and completed all practical tasks.
