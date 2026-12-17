\# Entreprise X — Reverse Connections \& Egress Filtering



\## 1. Project Overview



This project demonstrates how outbound connections from an internal Windows host can be controlled and monitored using firewall egress filtering and network intrusion detection.



The objective is to show why allowing all outbound traffic creates security risks and how restrictive firewall policies can reduce those risks.



\## 2. Lab Architecture



The project uses a virtual cybersecurity lab built with GNS3, VirtualBox, pfSense, Cisco routers and Suricata.



Main components:



\- \*\*Windows 7:\*\* Test workstation — `192.168.40.21`

\- \*\*Kali Linux:\*\* Security testing workstation — `192.168.2.3`

\- \*\*pfSense:\*\* Firewall controlling network traffic — `192.168.2.254`

\- \*\*Suricata:\*\* Network intrusion detection

\- \*\*GNS3:\*\* Network topology simulation

\- \*\*Cisco routers:\*\* Inter-VLAN routing



\## 3. Network Security Objective



The main objective is to restrict unnecessary outbound traffic from Windows 7 while preserving legitimate internal communications and HTTPS access.



The firewall policy allows:

\- Communication with authorized internal VLANs.

\- DNS queries to the configured DNS server.

\- HTTPS traffic over TCP port 443.



Other outbound traffic is blocked by the dedicated egress filtering rule.



\## 4. Security Testing



The following tests were performed:



| Test | Expected result | Observed result |

|---|---|---|

| HTTPS access | Allowed | Successful |

| HTTP access | Blocked | Blocked |

| Firewall logging | Record blocked traffic | Confirmed |



\## 5. Security Monitoring



pfSense firewall logs recorded blocked outbound connection attempts originating from Windows 7.



Suricata also reported TCP stream retransmission alerts. These alerts are documented separately and are not interpreted as proof of malicious activity.



\## 6. Project Scope



This is a controlled educational lab using harmless network traffic.



No malicious payloads, reverse shells, credential theft or unauthorized access techniques are used.



\## 7. Expected Outcome



The project demonstrates:

\- The importance of outbound traffic control.

\- The role of firewall rules in reducing network exposure.

\- The value of firewall logging.

\- The difference between firewall enforcement and IDS detection.

\- Practical network security monitoring and documentation.

