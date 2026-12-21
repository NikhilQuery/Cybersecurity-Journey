# Room 8: Networking Concepts (TryHackMe)

## 🎯 Objective
To understand core networking architectures (OSI and TCP/IP models), IP addressing, transport layer protocols (TCP/UDP), data encapsulation, and raw TCP port interaction using telnet.

## 🛠️ Concepts & Protocols Covered
- **OSI & TCP/IP Models:** Mapping the 7 OSI layers (Data Link Layer 2, Network Layer 3, Transport Layer 4, Presentation Layer 6) to the TCP/IP suite (Application, Transport, Internet, and Link layers).
- **IP Addressing & Subnets:** Distinguishing valid vs. invalid IPv4 addresses and identifying private IP ranges (10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16) vs. public IP addresses (49.69.147.197).
- **TCP vs. UDP & Port Numbers:** Understanding the TCP three-way handshake (SYN, SYN-ACK, ACK) and port ranges (1-65535).
- **Data Encapsulation & telnet:** Identifying Protocol Data Units (Segment for TCP, Datagram for UDP, Frame for WiFi/Link layer) and manually querying an HTTP server (lighttpd/1.4.63) over port 80 using telnet.

## 📝 Key Learnings
1. **Traffic & IP Triage:** Differentiating internal private IPs from external public IPs to quickly identify the source of network events in SOC logs.
2. **Transport & Encapsulation:** Recognizing how data is packaged across layers and how TCP establishes reliable connections via the three-way handshake.
3. **Banner Grabbing with telnet:** Connecting directly to open TCP ports from the command line to inspect service banners and HTTP responses.

## ✅ Result
Successfully analyzed network layers, identified IP address types, interacted with a web server over port 80 using telnet to retrieve the hidden flag, and completed all practical tasks.
