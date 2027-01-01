# Room 16: DNS in Detail (TryHackMe)

## 🎯 Objective
To understand how the Domain Name System (DNS) translates human-readable domain names into IP addresses, explore domain hierarchy and record types, and trace the full DNS resolution process.

## 🛠️ Commands & Concepts Covered
- **Domain Hierarchy:** Structuring domains from the Root (.), Top-Level Domains (gTLD like .com and ccTLD like .co.uk), Second-Level Domains (tryhackme.com, max 63 chars), to Subdomains (max 253 total chars).
- **DNS Record Types:** Identifying A (IPv4), AAAA (IPv6), CNAME (domain alias), MX (mail server with priority flags), and TXT (SPF/DMARC/verification strings).
- **DNS Resolution Flow:** Tracing queries across Local Cache, Recursive DNS Server (ISP), Root DNS Server, TLD Server, and Authoritative Nameservers.
- **Caching & Practical Queries (TTL):** Understanding Time To Live (TTL) caching values and querying live DNS records (CNAME, TXT, MX, A) for website.thm.

## 📝 Key Learnings
1. **DNS Log & Traffic Triage:** Analyzing DNS queries and record types (TXT, CNAME, A) helps SOC analysts detect phishing infrastructure, domain spoofing, and malware C2 tunneling.
2. **Email Security Verification:** Inspecting MX and TXT records (SPF and DMARC policies) to verify legitimate mail servers during phishing investigations.
3. **Resolution & Caching Behavior:** Understanding recursive vs. authoritative lookups and TTL values to troubleshoot domain resolution anomalies and cache poisoning.

## ✅ Result
Successfully analyzed DNS hierarchy, queried A, MX, CNAME, and TXT records (THM{7012BBA60997F35A9516C2E16D2944FF}), and completed all practical tasks.
