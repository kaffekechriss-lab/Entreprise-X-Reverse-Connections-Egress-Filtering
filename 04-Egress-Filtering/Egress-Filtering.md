\# Egress Filtering — Entreprise X



\## 1. Objective



Egress filtering controls traffic leaving an internal network.



The objective is to prevent unnecessary outbound connections while preserving authorized network services.



\## 2. Firewall Configuration



The filtering policy was implemented on pfSense under:



\*\*Firewall → Rules → LAN\*\*



A dedicated alias identifies the Windows 7 workstation:



\- Alias: `WINDOWS7\_EGRESS\_HOST`

\- IP address: `192.168.40.21`



\## 3. Implemented Policy



| Rule | Source | Destination | Protocol / Port | Action |

|---|---|---|---|---|

| Allow Internal Networks | Windows 7 | Enterprise X VLANs | Any | Pass |

| Allow DNS Egress | Windows 7 | 1.1.1.1 | UDP 53 | Pass |

| Allow HTTPS Egress | Windows 7 | Any | TCP 443 | Pass |

| Block Other Egress | Windows 7 | Any | Any | Block |



The blocking rule has logging enabled.



The rules are evaluated in their configured order.



\## 4. Testing



The following tests were performed from Windows 7:



\### HTTPS test



Destination: `https://example.com`



Result: Successful access.



Destination: `https://www.google.com`



Result: Successful access.



\### HTTP test



Destination: `http://neverssl.com`



Result: Access unsuccessful.



The firewall logs also recorded blocked outbound TCP connection attempts to destination port 80 from `192.168.40.21`.



\## 5. Firewall Log Analysis



The pfSense logs included entries matching:



\- Interface: LAN

\- Rule: Block Windows7 Other Egress

\- Source IP: `192.168.40.21`

\- Destination port: `80`

\- Protocol: TCP

\- TCP flag: SYN



A SYN flag indicates an attempt to initiate a TCP connection.



These entries provide evidence that the firewall blocked outbound HTTP connection attempts.



\## 6. Security Benefits



Egress filtering helps:



\- Reduce unnecessary outbound communications.

\- Restrict unauthorized network access.

\- Limit opportunities for unwanted external connections.

\- Improve network visibility through firewall logging.



\## 7. Limitations



Allowing HTTPS does not guarantee that all encrypted traffic is legitimate.



Additional controls, such as destination allowlisting, DNS filtering, proxy inspection and endpoint security, may be necessary.



\## 8. Conclusion



The tests demonstrate that pfSense can enforce a restrictive outbound traffic policy for a specific internal workstation without changing the general access policy of other VLANs.

