\# Lab Configuration — Entreprise X



\## 1. Virtual Environment



The laboratory is built using:



\- GNS3 for network topology simulation.

\- VirtualBox for virtual machines.

\- pfSense 2.7.2-RELEASE as the firewall.

\- Cisco routers for network connectivity.

\- Suricata for network intrusion detection.



\## 2. Test Systems



| System | IP Address | Role |

|---|---|---|

| Windows 7 | 192.168.40.21 | Egress filtering test workstation |

| Kali Linux | 192.168.2.3 | Security testing workstation |

| pfSense LAN | 192.168.2.254 | Firewall management interface |



\## 3. Windows 7 Egress Filtering Alias



A pfSense alias was created:



\- Name: `WINDOWS7\_EGRESS\_HOST`

\- Type: Host(s)

\- Address: `192.168.40.21`

\- Description: Windows 7 - Egress Filtering Test



This alias allows firewall rules to target the Windows 7 workstation specifically.



\## 4. Firewall Rules



The following rules were configured on pfSense LAN:



1\. Anti-Lockout Rule.



