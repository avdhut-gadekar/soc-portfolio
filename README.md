# SOC & Blue Team Home Lab Portfolio

Hands-on SOC / Incident Response / Threat Hunting labs using Splunk, Wireshark, Metasploit, Thunderbird, and CyberChef.

## Projects

1. **EternalBlue (MS17-010) → Meterpreter → WannaCry Simulation**
   - Attack lifecycle, SMB exploitation, post-exploitation enumeration, impact simulation, remediation.
2. **FTP Misconfiguration → Website Defacement**
   - `vsftpd` anonymous write, `index.html` overwrite, FIM & log detection controls.
3. **Network Packet Analysis with Wireshark**
   - SYN port scan, plaintext HTTP POST payload, DNS queries, TCP retransmissions, TCP conversations.
4. **Splunk BOTS v3 — Apache Struts2 RCE Investigation**
   - 1.94M events, attacker `192.168.8.103`, URI `/frothlyinventory/integration/saveGangster.action`, victim `192.168.9.30`, Cisco ASA + Sysmon pivot, 3-panel dashboard.
5. **Phishing Email Investigation & SOC Triage**
   - SPF/DKIM/DMARC failures, Reply-To mismatch, Base64 attachment decode, SHA-256 IOC, verdicts.

## Detection Engineering
- SPL queries: `detections/spl/`
- Sigma rules: `detections/sigma/`

## Disclaimer
All labs were performed in isolated local environments or using public datasets (Splunk BOTS v3) for defensive/educational purposes only.
