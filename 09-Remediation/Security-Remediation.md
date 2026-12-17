\# Security Remediation — Entreprise X



\## 1. Objective



This document presents security improvements based on the findings of the Reverse Connections and Egress Filtering laboratory.



The recommendations aim to strengthen outbound traffic control, improve network visibility and reduce exposure to unauthorized external communications.



\## 2. Finding 1 — Unrestricted Outbound Traffic Risk



\*\*Observation:\*\*



Allowing unnecessary outbound connections can expose internal systems to unwanted external communication.



\*\*Recommendation:\*\*



\- Apply restrictive egress filtering.

\- Allow only required protocols and services.

\- Use destination allowlisting where practical.

\- Review outbound firewall rules regularly.



\## 3. Finding 2 — HTTPS Monitoring Limitations



\*\*Observation:\*\*



HTTPS traffic was permitted through TCP port 443.



Port-based filtering alone cannot establish whether an encrypted connection is legitimate.



\*\*Recommendation:\*\*



\- Monitor unusual external destinations.

\- Apply DNS filtering.

\- Consider an approved web proxy.

\- Use application-aware security controls where available.



\## 4. Finding 3 — Network Detection and Visibility



\*\*Observation:\*\*



Suricata generated TCP retransmission alerts, but no specific

