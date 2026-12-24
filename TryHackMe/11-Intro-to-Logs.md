# Room 11: Intro to Logs (TryHackMe)

## 🎯 Objective
To understand log types, formats, and standards, configure centralized log collection with rsyslog, manage log retention via logrotate, and apply parsing, normalisation, and enrichment for threat detection.

## 🛠️ Tools & Concepts Covered
- **Log Types, Formats & Standards:** Categorizing logs (Web Server Log, Security Logs), identifying formats (Combined), and reviewing standards (Syslog, CEE, NIST SP 800-92).
- **Log Collection & Investigation (rsyslog):** Analyzing /var/log/gitlab/nginx/access.log and configuring rsyslog to detect repeated SSH login attempts (stansimon) and malicious root reverse-shell cron jobs.
- **Log Management (logrotate):** Configuring hourly log rotation, compressed archive retention (24 copies), and integrity hashing (hashes_2023-08-14_rsyslog_sshd.txt).
- **Log Processing Pipeline:** Understanding raw log parsing, Normalisation (standardizing fields for querying), and Enrichment (adding context like IP reputation/geolocation).

## 📝 Key Learnings
1. **Incident Reconstruction:** Correlating web server, SSH, and cron logs to answer what happened, when, where, and who was responsible during a breach.
2. **Proactive Threat Hunting:** Identifying brute-force attacks and reverse shells (/dev/tcp/...) directly inside Linux rsyslog outputs.
3. **Log Lifecycle & Integrity:** Using logrotate with hashing to prevent disk exhaustion while preserving tamper-evident forensic evidence.

## ✅ Result
Successfully configured rsyslog and logrotate, uncovered brute-force and reverse-shell indicators in server logs, and completed all practical tasks.
