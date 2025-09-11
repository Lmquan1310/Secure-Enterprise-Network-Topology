Secure Enterprise Network Topology

📌 Overview
<img width="912" height="544" alt="image" src="https://github.com/user-attachments/assets/bd852465-371a-4f24-9ddf-a2fb40b65ce4" />


This repository contains the design and configuration of a secure enterprise network lab built using Cisco devices (ASA Firewall, Routers, Switches). The project simulates a real-world enterprise environment with segmented VLANs, DMZ servers, Inside services, AAA authentication, and site-to-site VPN connectivity.

🏗️ Network Design

ASA Firewall: Separates security zones (Inside – 100, DMZ – 50, Outside – 0), enforces ACLs, NAT/PAT, and firewall rules.

Inside VLANs: Department-based segmentation (IT, HR, Finance, Marketing, Operations, Accounting) with redundancy via Core & Standby switches.

DMZ Servers: Public-facing services (Web, Mail, DNS) accessible from the Internet with strict ACL and NAT rules.

Inside Servers: Syslog, FTP, and AAA server for centralized management, monitoring, and authentication.

Edge Router: Provides Internet access with NAT/PAT and acts as VPN endpoint for site-to-site connection.

Remote Site (R5): Connected via GRE/VPN tunnel to simulate inter-site communication.

🔐 Security Features

Firewall rules enforcing default deny from Outside to Inside.

AAA (RADIUS) for centralized device login authentication.

Syslog server integration for monitoring and accounting.

FTP server to  back-up file and SMNP to remotely control configuration.

VPN site-to-site for secure inter-site communication.

VLAN segmentation to minimize lateral movement in case of compromise.

🚀 How to Use

Open the Packet Tracer project file (.pkt).

Start devices and verify connectivity between Inside, DMZ, and Outside.

Test AAA authentication by SSH login to ASA, Core/Standby switch, or Edge router.

Generate traffic to verify firewall rules, NAT, and VPN functionality.

📄 Key Learning Outcomes

Hands-on experience with ASA Firewall configuration.

Understanding of VLAN segmentation, NAT/PAT, and ACLs.

Deployment of AAA authentication and centralized security management.

Building and troubleshooting VPN tunnels and GRE routing.

