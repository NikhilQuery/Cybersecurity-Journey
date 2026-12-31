# Room 15: Linux Strength Training (TryHackMe)

## 🎯 Objective
To master advanced Linux CLI file searching, hash cracking, Base64 decoding, GPG encryption/decryption, MySQL database querying, and privilege escalation in an end-to-end challenge.

## 🛠️ Commands & Concepts Covered
- **Advanced File Searching & Transfers:** Using find (-size, -user, -group, -newermt, -newerat), grep -iRl, tac, mv --, and scp for remote file transfers.
- **Hashing, Encoding & GPG (john, base64, gpg):** Identifying and cracking hashes (hash-identifier, john, gpg2john), decoding base64 -d, and encrypting/decrypting files with gpg (AES-128/AES-256).
- **SQL Database Enumeration (mysql / MariaDB):** Starting MySQL services, loading .sql backups (source employees.sql), and querying tables (SHOW DATABASES, USE, SHOW TABLES, DESCRIBE, SELECT * FROM).
- **Lateral Movement & Root Escalation (ssh & sudo):** Pivoting across user accounts (sarah, sameer, james) using discovered credentials and escalating privileges to root.

## 📝 Key Learnings
1. **End-to-End Incident Investigation:** Combining log analysis, credential discovery in chatlogs/backups, and lateral movement tracking to reconstruct a full compromise chain.
2. **Database & Artifact Inspection:** Loading and querying local SQL database dumps from the Linux CLI to audit sensitive records and uncover hidden flags.
3. **Cryptography & De-obfuscation:** Distinguishing reversible encoding (base64), symmetric encryption (gpg), and password hashes during forensic triage.

## ✅ Result
Successfully cracked hashes, decrypted GPG archives, queried SQL databases (Flag{13490AB8}), escalated privileges to root (Flag{6$8$hyJSJ3KDJ3881}), and completed all tasks.
