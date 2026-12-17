\# Traffic Analysis — Entreprise X



\## 1. Objective



This document analyzes the network behavior observed during the egress filtering tests.



The objective is to understand how authorized and blocked outbound connections appear in firewall logs and network monitoring.



\## 2. Test Workstation



\- Operating system: Windows 7

\- IP address: `192.168.40.21`

\- Firewall: pfSense

\- Monitored interface: LAN



\## 3. HTTPS Traffic



Two HTTPS destinations were tested:



\- `https://example.com`

\- `https://www.google.com`



Both destinations were accessible.



The traffic used TCP port 443, which was permitted by the configured firewall policy.



\## 4. HTTP Traffic



The following destination was tested:



\- `http://neverssl.com`



Access was unsuccessful.



The pfSense firewall logs recorded blocked TCP connection attempts from the Windows 7 workstation.



One observed log entry contained:



| Field | Value |

|---|---|

| Interface | LAN |

| Firewall rule | Block Windows7 Other Egress |

| Source IP | 192.168.40.21 |

| Destination IP | 100.20.100.155 |

| Destination port | 80 |

| Protocol | TCP |

| TCP flag | SYN |



The SYN flag indicates an attempt to establish a TCP connection.



\## 5. Firewall and IDS Observations



The firewall logs provide direct evidence of blocked outbound HTTP attempts.



Suricata separately reported TCP stream excessive retransmission alerts.



The available observations do not establish that these Suricata alerts correspond to the same HTTP connections recorded by pfSense.



Therefore, the two observations are documented independently.



\## 

