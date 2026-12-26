# Room 12: Pyramid Of Pain (TryHackMe)

## 🎯 Objective
To understand the Pyramid of Pain framework in Cyber Threat Intelligence (CTI) and learn how different Indicators of Compromise (IoCs) are ranked based on how difficult or painful they are for an adversary to modify once detected.

## 🛠️ Tools & Concepts Covered
- **Hash Values (Trivial) & IP Addresses (Easy):** Analyzing file hashes (MD5, SHA-1, SHA-256), understanding how minor file modifications alter hashes, and investigating Fast Flux DNS techniques used to evade IP blocking.
- **Domain Names (Simple):** Identifying suspicious domains in sandbox reports (ANY.RUN), understanding Punycode/Unicode homograph attacks, and inspecting shortened URL redirects safely.
- **Host & Network Artifacts (Annoying):** Detecting malicious dropped executables (G_jugk.exe), suspicious process behaviors (regidle.exe), and identifying malware families like Emotet using HTTP User-Agent strings via tshark.
- **Tools (Challenging) & TTPs (Tough):** Using Fuzzy Hashing (SSDEEP / Context Triggered Piecewise Hashes) to detect file similarities and mapping adversary behaviors (such as Chimera's use of Cobalt Strike) to the MITRE ATT&CK Enterprise matrix.

## 📝 Key Learnings
1. **Adversary Pain Scale:** Blocking low-level indicators like hashes and IPs provides minimal friction, whereas detecting high-level Tools and TTPs forces attackers to rebuild infrastructure or abandon operations.
2. **Sandbox & Traffic Analysis:** Correlating process trees, network connections, and PCAP headers (tshark) to extract actionable host and network indicators during malware investigations.
3. **Behavioral Threat Hunting:** Leveraging the MITRE ATT&CK framework and fuzzy hashing to detect evolving malware variants and adversary techniques rather than relying solely on static signatures.

## ✅ Result
Successfully analyzed malware sandbox reports, PCAP captures, and MITRE ATT&CK mappings across all tiers of the Pyramid of Pain, completing the practical classification challenge (THM{PYRAMIDS_COMPLETE}).
