\# Suricata Detection — Entreprise X



\## 1. Objective



Suricata was used to monitor network traffic and identify suspicious or abnormal network behavior in the Entreprise X laboratory.



The objective was to compare firewall enforcement with network intrusion detection.



\## 2. Monitoring Configuration



\- Security tool: Suricata

\- Platform: pfSense

\- Monitored interface: LAN

\- Promiscuous mode: Enabled

\- Test workstation: Windows 7 (`192.168.40.21`)



\## 3. Observed Alerts



During the laboratory tests, Suricata displayed alerts with the following signature:



| Field | Observed value |

|---|---|

| SID | `1:2210054` |

| Signature | SURICATA STREAM excessive retransmissions |

| Protocol | TCP |

| Source | `192.168.40.21` |

| Destination | External network addresses |

&#x20;

The alerts indicate excessive TCP retransmissions observed by Suricata.



TCP retransmissions can result from network congestion, packet loss or connection problems. They do not, by themselves, prove malicious activity.



\## 4. Comparison with Firewall Logs



pfSense recorded blocked outbound HTTP connection attempts from Windows 7.



However, no specific Suricata alert corresponding to those firewall-blocked HTTP attempts was identified during this test.



This distinction is important:



\- \*\*pfSense:\*\* Enforced the outbound traffic policy and blocked unauthorized traffic.

\- \*\*Suricata:\*\* Reported TCP stream retransmission anomalies.



\## 5. Detection Limitations



An IDS alert is not necessarily proof of an attack.



Similarly, the absence of a specific Suricata alert does not mean that traffic was allowed or that the firewall failed.



Firewall enforcement

