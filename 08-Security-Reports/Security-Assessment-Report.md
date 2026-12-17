\# Entreprise X — Security Assessment Report

\## Reverse Connections \& Egress Filtering



\*\*Project:\*\* Entreprise X Cybersecurity Lab  

\*\*Assessment type:\*\* Network Security Assessment  

\*\*Firewall:\*\* pfSense 2.7.2  

\*\*IDS:\*\* Suricata  

\*\*Test workstation:\*\* Windows 7 — 192.168.40.21



\---



\## 1. Executive Summary



This project evaluated outbound network traffic controls in the Entreprise X virtual laboratory.



The objective was to demonstrate how egress filtering can reduce unnecessary outbound communications and improve network security.



A restrictive firewall policy was configured on pfSense for a specific Windows 7 workstation.



The tests confirmed that HTTPS access was successful while HTTP access was blocked.



Firewall logs provided evidence of blocked outbound connection attempts.



\## 2. Assessment Objectives



The assessment focused on:



\- Restricting unnecessary outbound traffic.

\- Allowing authorized internal communications.

\- Preserving DNS and HTTPS connectivity.

\- Recording blocked connection attempts.

\- Observing network activity through Suricata.

\- Understanding the limitations of port-based filtering.



\## 3. Laboratory Environment



| Component | Configuration |

|---|---|

| Firewall | pfSense 2.7.2 |

| IDS | Suricata |

| Network simulation | GNS3 |

| Virtualization | VirtualBox |

| Windows test host |

