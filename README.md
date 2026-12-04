# Secure Multi-Site WAN Routing & Firewall Policy Enforcement

## 📌 Project Overview
A multi-site Wide Area Network (WAN) simulation designed in **Cisco Packet Tracer** to establish dynamic routing across remote branch offices while enforcing strict traffic filtering and secure remote administration.

## 🗺️ Network Topology
![WAN Topology](topology.png)

## 🛠️ Technologies & Security Controls
* **Dynamic Routing:** Single-Area OSPF (Area 0) configured with passive interfaces on LAN segments.
* **Traffic Filtering:** Standard & Extended Access Control Lists (ACLs) restricting unauthorized subnet access and specific protocols.
* **Secure Management:** Encrypted SSHv2 enabled with RSA keys, local user authentication, and Telnet disabled (`transport input ssh`).
* **Switch Security:** Basic port hardening and administrative interface protection.

## ✅ Verification & Testing
* Verified OSPF neighbor adjacencies (`show ip ospf neighbor`) and dynamic route propagation (`show ip route`).
* Tested Extended ACL rules (`show access-lists`) by confirming permitted traffic succeeds while restricted traffic is dropped.
![Verification](verification.png)

## 🚀 How to Run
1. Download `Project2_Secure_WAN_OSPF_ACL__k6QnC.pkt`.
2. Open in **Cisco Packet Tracer** and test remote SSH login (`ssh -l admin <router-ip>`) or inspect `router-config.txt`.
