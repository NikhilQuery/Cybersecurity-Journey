# Room 14: Intro to LAN (TryHackMe)

## 🎯 Objective
To understand Local Area Network (LAN) topologies, core networking devices, subnetting fundamentals, and essential local protocols like ARP and DHCP.

## 🛠️ Commands & Concepts Covered
- **LAN Topologies:** Comparing Star, Bus, and Ring layouts to understand network reliability, scalability, and single points of failure (THM{TOPOLOGY_FLAWS}).
- **Network Hardware (Switch & Router):** Understanding how switches forward frames locally within a LAN and how routers direct packets across networks.
- **Subnetting & IP Addressing:** Dividing networks using 32-bit subnet masks (0-255 octets) and identifying Network Address, Host Address, and Default Gateway.
- **ARP & DHCP Protocols:** Mapping IP to MAC addresses via ARP Request/Reply and automating IP assignment through the DHCP DORA process (Discover, Offer, Request, ACK).

## 📝 Key Learnings
1. **LAN Protocol Triage (ARP & DHCP):** Recognizing normal ARP broadcasts and DHCP lease exchanges helps SOC analysts detect ARP spoofing or rogue DHCP servers.
2. **Network Segmentation:** Using subnetting to isolate internal departments, improve efficiency, and restrict unauthorized lateral movement.
3. **Topology & Routing Flow:** Tracing how internal hosts communicate locally via switches and reach external networks through the default gateway.

## ✅ Result
Successfully analyzed LAN topology failure points, mastered subnetting along with ARP and DHCP packet flows, and completed all practical tasks.
