# Room 1: Offensive Security Intro (TryHackMe)

## 🎯 Objective
To understand the fundamentals of offensive security (Ethical Hacking) and discover hidden pages on a dummy bank website (FakeBank).

## 🛠️ Tools & Commands Used
- **Dirb:** Used to brute-force and discover hidden directories/pages on the web server.
  ```bash
  dirb http://fakebank.com
  ```

## 📝 Key Learnings
1. **Offensive Security:** Thinking like an attacker to find and exploit system vulnerabilities before malicious hackers do (Red Team).
2. **Defensive Security:** Protecting systems from cyberattacks, monitoring logs, and responding to incidents (Blue Team).
3. **Directory Brute-forcing:** How automated tools use wordlists to find hidden web pages like `/bank-transfer`.

## ✅ Result
Successfully discovered the hidden `/bank-transfer` page and completed the lab simulation.
