\# Reverse Connection Simulation — Entreprise X



\## 1. Introduction



A reverse connection occurs when an internal system initiates a connection toward an external system.



Unlike a traditional inbound connection, the communication begins from inside the network.



This matters because many firewalls allow some outbound connections by default.



\## 2. Security Risk



If outbound traffic is not restricted, an internal workstation could communicate with an unauthorized external destination.



An attacker may attempt to abuse permitted outbound protocols, such as HTTP or HTTPS, to maintain communication with a compromised system.



This project explains that risk from a defensive perspective.



\## 3. Laboratory Simulation



The Windows 7 workstation (`192.168.40.21`) was used to test outbound network access.



Two types of traffic were examined:



\- HTTPS traffic over TCP port 443.

\- HTTP traffic over TCP port 80.



The tests used ordinary web requests and harmless destinations. No reverse shell, remote command execution or malicious payload was used.



\## 4. Observed Results



| Traffic | Firewall policy | Observed result |

|---|---|---|

| HTTPS | Allowed | Connection successful |

| HTTP | Blocked | Connection unsuccessful |



The tests demonstrate that outbound connectivity can be restricted according to protocol and destination port.



\## 5. Important Security Lesson



Allowing HTTPS does not automatically make outbound communication safe.



Legitimate encrypted traffic and unauthorized communication can both use TCP port 443.



Therefore, port-based filtering alone is not a complete defense.



Additional security controls may include:



\- Destination allowlisting.

\- DNS filtering.

\- Proxy-based inspection.

\- Network monitoring.

\- Endpoint protection.

\- Application control.



\## 6. Conclusion





