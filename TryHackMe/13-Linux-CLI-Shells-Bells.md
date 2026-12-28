# Room 13: Linux CLI - Shells Bells (TryHackMe)

## 🎯 Objective
To investigate a compromised Linux web server (tbfc-web01) using core command line utilities, locate hidden files and malicious scripts, analyze authentication logs, and audit root bash history.

## 🛠️ Commands & Concepts Covered
- **Hidden File Enumeration (ls -la & cat):** Uncovering dot-prefixed hidden files (.guide.txt) inside directories (Guides) and inspecting their contents.
- **Log Filtering & Malware Hunting (grep & find):** Searching /var/log/auth.log for "Failed password" brute-force attempts and locating suspicious shell scripts (eggstrike.sh) with find /home/socmas -name *egg*.
- **Privilege Escalation (sudo su & whoami):** Switching to the root user to access restricted system files like /etc/shadow.
- **Command History Auditing (history & .bash_history):** Inspecting /root/.bash_history to trace post-exploitation commands executed by an attacker.

## 📘 Key Learnings
1. **Linux Incident Triage:** Combining grep on /var/log/auth.log and find across user directories to quickly spot brute-force sources and dropped malicious scripts.
2. **Hidden Persistence & Scripts:** Understanding how attackers hide files with leading dots (.) and use .sh shell scripts to automate malicious actions.
3. **Forensic Auditing via Bash History:** Reviewing .bash_history for privileged accounts (root) to reconstruct an intruder's exact actions on a compromised host.

## ✅ Result
Successfully investigated the Linux server, uncovered the malicious eggstrike.sh script and root bash history clues, extracted all flags, and completed all practical tasks.
