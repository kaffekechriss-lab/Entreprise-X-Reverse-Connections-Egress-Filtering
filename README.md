\# Entreprise X — Reverse Connections \& Egress Filtering



\## Project Overview



This project demonstrates how outbound network connections can be controlled and monitored in a simulated enterprise environment.



The objective is to understand how egress filtering reduces unnecessary outbound traffic, how firewall rules enforce network policies, and how Suricata contributes to network security monitoring.



\## Lab Environment



\- \*\*Virtualization:\*\* GNS3 and VirtualBox

\- \*\*Firewall:\*\* pfSense 2.7.2

\- \*\*IDS/IPS:\*\* Suricata

\- \*\*Test client:\*\* Windows 7 — `192.168.40.21`

\- \*\*Security monitoring:\*\* pfSense firewall logs and Suricata alerts



\## Security Objectives



\- Understand outbound and reverse connection concepts.

\- Apply egress filtering to a specific internal host.

\- Allow selected outbound services while blocking others.

\- Monitor firewall events.

\- Analyze Suricata alerts and TCP traffic behavior.

\- Document findings and recommend security improvements.



\## Egress Filtering Tests



The Windows 7 test machine was subjected to the following policy:



| Test | Expected result | Observed result |

|---|---|---|

| HTTPS access to example.com | Allowed | Successful |

| HTTPS access to Google | Allowed | Successful |

| HTTP access to neverssl.com | Blocked | Blocked |



The pfSense firewall logs recorded blocked outbound TCP connection attempts on port 80 from `192.168.40.21`.



\## Suricata Monitoring



Suricata was used to monitor network traffic on the LAN interface.



An alert related to excessive TCP retransmissions was observed:



\- \*\*SID:\*\* `1:2210054`

\- \*\*Signature:\*\* `SURICATA STREAM excessive retransmissions`



This alert indicates abnormal TCP retransmission behavior. It does not, by itself, prove malicious activity or confirm that Suricata blocked the traffic.



No specific Suricata alert matching the blocked HTTP test was identified.



\## Key Findings



\- Egress filtering can restrict outbound traffic based on defined firewall rules.

\- HTTPS connectivity remained available while HTTP was blocked for the test host

