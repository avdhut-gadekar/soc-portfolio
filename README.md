# SOC & Blue Team Home Lab Portfolio

Hands-on SOC, Incident Response, Network Analysis, and Threat Hunting labs using **Splunk, Wireshark, Metasploit, Thunderbird, and CyberChef**.

> **Disclaimer:** All labs were performed in isolated local environments or using public datasets (Splunk BOTS v3) for defensive and educational purposes only.

---

## Table of Contents

1. [EternalBlue (MS17-010) → WannaCry Simulation](#1-eternalblue-ms17-010--meterpreter--wannacry-simulation)
2. [FTP Misconfiguration → Website Defacement](#2-ftp-misconfiguration--website-defacement)
3. [Wireshark Network Packet Analysis](#3-network-packet-analysis-with-wireshark)
4. [Splunk BOTS v3 — Apache Struts2 RCE Investigation](#4-splunk-bots-v3--apache-struts2-rce-investigation)
5. [Phishing Email Investigation & SOC Triage](#5-phishing-email-investigation--soc-triage)
6. [Detection Engineering (SPL & Sigma)](#detection-engineering)

---

## 1. EternalBlue (MS17-010) → Meterpreter → WannaCry Simulation

📝 **Medium Blog:** https://medium.com/@avdhutgadekar77/comprehensive-cyber-attack-simulation-eternalblue-ms17-010-post-exploitation-enumeration-and-f7c76f1d14d6

- **Environment:** Kali Linux (`10.0.2.15`) → Windows 7 SP1 x64 (`10.0.2.3`) — isolated VirtualBox lab
- **Tools:** Nmap, Metasploit Framework, Meterpreter
- **MITRE ATT&CK:** T1046, T1210, T1059, T1083, T1005, T1041, T1105, T1486

### Summary
Performed full attack lifecycle: Nmap identified SMB port `445/tcp`, exploited MS17-010 with `exploit/windows/smb/ms17_010_eternalblue`, obtained Meterpreter session, enumerated `C:\Users\vboxuser\Desktop` (`financial_records.txt`, `medical_records.txt`, `sensitive_docs.txt`), exfiltrated `Desert.jpg`, uploaded `WannaCry.exe`, and simulated ransomware impact (`Wana Decrypt0r 2.0`, `.wnry/.eky` files, $300 BTC demand).

### Evidence
<img width="960" height="1078" alt="Execution (1)" src="https://github.com/user-attachments/assets/f00d5d99-7d10-46a2-968c-f14c52708def" />

<img width="1917" height="1078" alt="Execution (3)" src="https://github.com/user-attachments/assets/9a027151-87ad-4d40-83b1-dfeadb77ccc6" />

<img width="1913" height="1077" alt="Execution (4)" src="https://github.com/user-attachments/assets/5202e597-b03e-4c3d-beec-94112da200f8" />
<img width="1917" height="1078" alt="Execution (5)" src="https://github.com/user-attachments/assets/7e12cb25-29e9-46c1-8cb9-528c8f67fbe3" />
<img width="1917" height="1078" alt="Execution (6)" src="https://github.com/user-attachments/assets/0b9f8509-beb3-41fb-a560-10300d2c8fd6" />
<img width="1903" height="1063" alt="Execution (2)" src="https://github.com/user-attachments/assets/27619c0c-c24f-4c8f-97d2-1967a31901e8" />
<img width="1917" height="1078" alt="Execution (7)" src="https://github.com/user-attachments/assets/45286f55-66cd-4541-816d-073ee7d76640" />
<img width="1917" height="1078" alt="Execution (8)" src="https://github.com/user-attachments/assets/57c24a0f-2ec2-4f93-a3c9-8fdaf3644e26" />
<img width="1917" height="1078" alt="Execution (9)" src="https://github.com/user-attachments/assets/2387fb74-babc-4e6e-a05e-0d71dfa04d9c" />
<img width="1917" height="1078" alt="Execution (10)" src="https://github.com/user-attachments/assets/8be6c8c0-15ca-4ad5-b1d4-84595117831f" />
<img width="1917" height="1078" alt="Execution (11)" src="https://github.com/user-attachments/assets/03640cd6-dbc2-49e4-b880-c4ec4bf7a738" />
<img width="1917" height="1078" alt="Execution (12)" src="https://github.com/user-attachments/assets/c23e5b3c-74cf-4569-bd43-9bea02ecaf7f" />
<img width="1917" height="1078" alt="Execution (12)" src="https://github.com/user-attachments/assets/6bed026d-9ff2-4ec1-b535-526e7b95a0ba" />


### Defensive Controls
- Disable SMBv1 (`sc config mrxsmb10 start= disabled`) and apply MS17-010 patch (KB4012212).
- Block inbound SMB (`445`) and suspicious reverse shell egress (`4444`).
- Monitor Sysmon/EDR for mass file renaming (`.wnry`) and suspicious process creation.

---

## 2. FTP Misconfiguration → Website Defacement

📝 **Medium Blog:** `https://medium.com/@avdhutgadekar77/ftp-misconfiguration-leading-to-website-defacement-lab-walkthrough-soc-remediation-6cb35e345c84`

- **Environment:** Linux VM running `vsftpd` + web server
- **Tools:** `apt`, `vsftpd`, FTP client, browser
- **MITRE ATT&CK:** T1190, T1491

### Summary
Configured `vsftpd` with `anonymous_enable=YES`, `write_enable=YES`, and `anon_upload_enable=YES`. Logged in anonymously and overwrote `index.html` via `put index.html`, defacing the website. Documented detection and remediation controls.

### Evidence

<img width="940" height="672" alt="image" src="https://github.com/user-attachments/assets/618f9279-10eb-468d-b2c9-91ccc612d08f" />
<img width="940" height="676" alt="image" src="https://github.com/user-attachments/assets/9fdc161e-1065-4df1-822a-f5c1c4675218" />
<img width="940" height="651" alt="image" src="https://github.com/user-attachments/assets/c6cc3e31-9aff-429a-973d-60845a6f4cd5" />
<img width="940" height="641" alt="image" src="https://github.com/user-attachments/assets/72e2309e-0a18-418f-bf6e-521ec35ae088" />
<img width="940" height="753" alt="image" src="https://github.com/user-attachments/assets/9f32050b-aed1-4a3c-999f-d5d46bbecc6f" />
<img width="940" height="678" alt="image" src="https://github.com/user-attachments/assets/b9f7c2ff-5f34-4aba-8fda-78ba95e2b6d3" />
<img width="1048" height="881" alt="image" src="https://github.com/user-attachments/assets/9503d161-b27f-42a3-b37d-fa650699a883" />


### Defensive Controls
- Set `anonymous_enable=NO` and remove write permissions on `/var/www/html`.
- Alert on `anonymous` login and `STOR`/`PUT` in `/var/log/vsftpd.log`.
- Enable File Integrity Monitoring (Wazuh/AIDE) on web files; replace FTP with SFTP.

---

## 3. Network Packet Analysis with Wireshark

📝 **Medium Blog:** ``

- **Environment:** Windows host (`10.95.150.68`), DNS `10.95.150.64`
- **Tools:** Wireshark, Nmap, Python HTTP server, PowerShell/curl
- **MITRE ATT&CK:** T1046, T1041, T1071.004, T1498

### Summary
Captured live loopback and Wi-Fi traffic in Wireshark to detect:
- TCP SYN port scan (`tcp.flags.syn == 1 && tcp.flags.ack == 0`)
- Plaintext HTTP POST exfiltration payload (`http.request.method == "POST"`)
- DNS queries and suspicious domains (`dns.flags.response == 0`)
- TCP SYN-ACK retransmissions (`tcp.analysis.retransmission`) and top TCP conversations

### Evidence
<img width="1917" height="1078" alt="Screenshot 2026-12-22 120112" src="https://github.com/user-attachments/assets/7d2d26da-8d45-493f-9b57-1285f6d5dec0" />
<img width="1917" height="1042" alt="Screenshot 2026-12-22 120537" src="https://github.com/user-attachments/assets/0405c892-ce0c-4d4b-9d6f-e77edbb03326" />
<img width="1917" height="1077" alt="Screenshot 2026-12-22 121244" src="https://github.com/user-attachments/assets/0acd69c6-4164-4e61-832d-4913a9cc5df1" />
<img width="1917" height="1077" alt="Screenshot 2026-12-22 121244" src="https://github.com/user-attachments/assets/6ff6f09e-2a52-479c-9849-d4dd73f49b10" />
<img width="1917" height="1075" alt="Screenshot 2026-12-22 122320" src="https://github.com/user-attachments/assets/91456fc3-b9c8-4272-8926-76d0fe55d7ae" />
<img width="1917" height="1078" alt="Screenshot 2026-12-22 122405" src="https://github.com/user-attachments/assets/018b503a-168f-47f3-9d95-236c22e51da0" />
<img width="1917" height="1075" alt="Screenshot 2026-12-22 122554" src="https://github.com/user-attachments/assets/77f3d30d-1ec9-467c-8045-81b20b3777ca" />

### Defensive Controls
- Alert on multi-port SYN scans from single hosts; apply rate limiting and segmentation.
- Enforce HTTPS/TLS and inspect outbound POST traffic for sensitive data.
- Monitor NXDOMAIN spikes and high-entropy subdomains for DNS tunneling/DGA.

---

## 4. Splunk BOTS v3 — Apache Struts2 RCE Investigation

📝 **Medium Blog:** `https://medium.com/@avdhutgadekar77/splunk-bots-v3-incident-investigation-detecting-apache-struts2-rce-post-exploitation-from-ec03d34c52a6`

- **Dataset:** Splunk BOTS v3 (`botsv3`, 1,944,092 events, 107 sourcetypes, Aug 2018)
- **Tools:** Splunk Enterprise 10.4.2, SPL
- **MITRE ATT&CK:** T1046, T1190, T1059, T1071.001

### Summary
Investigated BOTS v3 logs in Splunk. Identified attacker `192.168.8.103` sending 17 HTTP POST requests to `/frothlyinventory/integration/saveGangster.action` on victim `192.168.9.30:8080` using User-Agent `python-requests/2.18.4`. Confirmed HTTP `200` responses with Apache Struts2 OGNL payloads (`@ognl.OgnlContext@DEFAULT_MEMBER_ACCESS`, `#iswin`, `#cmds=`). Pivoted across `cisco:asa`, `stream:http`, `access_combined`, `netstat`, and Sysmon logs on `FROTHLY-FW1` / `FYODOR-L`. Built a 3-panel SOC Classic Dashboard.

### Key IOCs
- **Attacker IP:** `192.168.8.103` (external NAT/VPN `107.77.213.96`, user `Fyodor`)
- **Victim Server:** `192.168.9.30` (`:80` SuiteCRM, `:8080` FrothlyInventory)
- **Exploited URI:** `/frothlyinventory/integration/saveGangster.action`
- **User-Agent:** `python-requests/2.18.4`

### Evidence
<img width="1911" height="1078" alt="Screenshot 2026-12-23 144440" src="https://github.com/user-attachments/assets/85ad7c57-5a99-45bb-b544-91dee4704384" />
<img width="1917" height="1073" alt="Screenshot 2026-12-23 144709" src="https://github.com/user-attachments/assets/d55e04ed-6691-4aae-8e69-232273f695f8" />
<img width="1917" height="1041" alt="Screenshot 2026-12-23 144732" src="https://github.com/user-attachments/assets/4999addc-a33c-4f2d-842d-874bbcada3f9" />
<img width="1917" height="1067" alt="Screenshot 2026-12-23 145225" src="https://github.com/user-attachments/assets/c7aff88b-3ff7-4b66-9df5-1e3a6a031362" />
<img width="1917" height="1076" alt="Screenshot 2026-12-23 145237" src="https://github.com/user-attachments/assets/add9525b-33be-47f2-a3aa-4d0b524cdbdd" />
<img width="1917" height="1028" alt="Screenshot 2026-12-23 145543" src="https://github.com/user-attachments/assets/8c300547-d376-4137-bacf-0699151c4e70" />
<img width="1903" height="1022" alt="Screenshot 2026-12-23 145601" src="https://github.com/user-attachments/assets/e743642a-2026-46cd-b460-6a9338e95ac3" />
<img width="1917" height="1073" alt="Screenshot 2026-12-23 145732" src="https://github.com/user-attachments/assets/fba77f30-21aa-46e9-9d23-325bfd7d8d6e" />
<img width="1917" height="1073" alt="Screenshot 2026-12-23 145732" src="https://github.com/user-attachments/assets/47108a99-9f21-477f-a101-8167b7b1c1a4" />
<img width="1917" height="1036" alt="Screenshot 2026-12-23 145955" src="https://github.com/user-attachments/assets/2ee2ec81-44a3-4b1e-bb18-66d372a922f3" />
<img width="1917" height="1015" alt="Screenshot 2026-12-23 150153" src="https://github.com/user-attachments/assets/6986fa3b-8693-4a13-ae9b-bac9e95dd822" />
<img width="1917" height="1025" alt="Screenshot 2026-12-23 150214" src="https://github.com/user-attachments/assets/03f18e0d-bc07-48d1-913c-9c068eda1f40" />
<img width="1917" height="1005" alt="Screenshot 2026-12-23 150251" src="https://github.com/user-attachments/assets/965eb16d-6560-4151-aef2-6ffbc89c2cda" />
<img width="1917" height="1078" alt="Screenshot 2026-12-23 150808" src="https://github.com/user-attachments/assets/f8e322ee-9a08-49a3-81e7-f8602e4457c2" />
<img width="1917" height="1060" alt="Screenshot 2026-12-23 151134" src="https://github.com/user-attachments/assets/91de525c-15d4-45bf-a745-2e83a2e1bfa7" />
<img width="1916" height="1073" alt="Screenshot 2026-12-23 152540" src="https://github.com/user-attachments/assets/7fdd3c08-5519-4025-8fb4-d7608afea0d7" />
<img width="1917" height="1015" alt="Screenshot 2026-12-23 152601" src="https://github.com/user-attachments/assets/ab0ee0a6-4807-4cd2-ba99-4a411fdfba9a" />
<img width="1917" height="1033" alt="Screenshot 2026-12-23 152634" src="https://github.com/user-attachments/assets/7e10b70c-e359-43d8-8d11-f06fda3bb586" />
<img width="1917" height="1026" alt="Screenshot 2026-12-23 152700" src="https://github.com/user-attachments/assets/f8ab9823-1297-4c14-ae2c-72ac547be1d5" />
<img width="1912" height="742" alt="Screenshot 2026-12-23 154207" src="https://github.com/user-attachments/assets/ec12bad9-7b9f-49b4-b8e8-10906536b527" />
<img width="1905" height="1078" alt="Screenshot 2026-12-23 174142" src="https://github.com/user-attachments/assets/866fe299-4343-41b0-820a-e296d91f74f1" />
<img width="1917" height="1076" alt="Screenshot 2026-12-23 174151" src="https://github.com/user-attachments/assets/029351d5-2e14-44cd-82fe-1e5da5af25f9" />
<img width="1762" height="478" alt="Screenshot 2026-12-23 154224" src="https://github.com/user-attachments/assets/6561124c-5cff-442e-ab38-97159dfd4f85" />

### Defensive Controls
- Detect OGNL strings (`ognl.`, `OgnlContext`, `DEFAULT_MEMBER_ACCESS`, `#cmds=`) in POST bodies to `.action` endpoints.
- Patch Struts2, deploy WAF rules, and restrict VPN/ASA pool access to internal web ports.
- Alert on scripted `python-requests` User-Agents targeting production apps.

## Detection Engineering

### SPL Queries

```spl
# 1. Struts2 OGNL POST payload
index=botsv3 sourcetype="stream:http" http_method=POST
| search form_data="*ognl*" OR form_data="*OgnlContext*" OR form_data="*DEFAULT_MEMBER_ACCESS*" OR form_data="*#cmds=*"
| stats count min(_time) as first_seen max(_time) as last_seen by src_ip, dest_ip, uri_path
| sort -count

# 2. Scripted python-requests targeting .action
index=botsv3 sourcetype="stream:http" http_user_agent="python-requests*" uri_path="*.action*"
| stats count values(uri_path) as targeted_endpoints by src_ip, dest_ip
| sort -count
```

### Sigma Rule — Apache Struts2 OGNL Injection

```yaml
title: Apache Struts2 OGNL Injection in HTTP POST
status: experimental
description: Detects OGNL expression payloads in HTTP POST bodies targeting .action endpoints
logsource:
  category: webserver
detection:
  selection_method:
    cs-method: 'POST'
  selection_uri:
    cs-uri-stem|endswith: '.action'
  selection_payload:
    cs-uri-query|contains:
      - 'ognl.'
      - 'OgnlContext'
      - 'DEFAULT_MEMBER_ACCESS'
      - '#cmds='
      - '#iswin'
  condition: selection_method and selection_uri and selection_payload
falsepositives:
  - Legitimate Struts2 applications with unusual OGNL usage
level: high
tags:
  - attack.initial_access
  - attack.t1190
```

---

## 5. Phishing Email Investigation & SOC Triage

📝 **Medium Blog:** `https://medium.com/@avdhutgadekar77/phishing-email-investigation-soc-triage-header-analysis-base64-payload-decoding-ioc-c656f2696ac4`

- **Tools:** Mozilla Thunderbird (Dark theme + Message Source), CyberChef (`From Base64`), SHA-256 file hash tool
- **MITRE ATT&CK:** T1566, T1566.001, T1566.002, T1204, T1027, T1585.002

### Summary
Triaged two synthetic phishing `.eml` samples:
1. **Invoice Phishing (MALICIOUS):**
   - From `billing@microsoft-verify-support.com`, Return-Path `bounce@evil-mailer.xyz`, Reply-To `recovery-desk@protonmail-support.top`
   - Sender IP `185.220.101.47` (`spf=fail`, `dkim=none`, `dmarc=fail`)
   - URL: `hxxp://microsoft-billing-portal[.]verify-login[.]top/invoice?id=88421`
   - Attachment `Invoice_88421.zip` (Base64) decoded via CyberChef to `SECRET_ATTACHMENT_PAYLOAD_DMMA_ENCODED_FLAG{phishing_lab1}`
   - SHA-256: `7ca34a31f6a7befe6c8e5a1acf304fb6b11f435b6600c7266dd0e77677730804`
2. **SSO Credential Phishing (SUSPICIOUS):**
   - From `it-support@corp-helpdesk-portal.com`, Reply-To `helpdesk@secure-sso-reset.net`
   - Sender IP `103.75.190.22` (`spf=softfail`, `dkim=pass`, `dmarc=none`)
   - URL: `hxxps://secure-sso-reset[.]net/auth/verify?user=analyst`

### Evidence
<img width="1917" height="1077" alt="Screenshot 2026-12-24 141057" src="https://github.com/user-attachments/assets/041cc1ae-fc0f-4df2-992d-c6c92c5385c9" />

<img width="1917" height="1015" alt="Screenshot 2026-12-24 141347" src="https://github.com/user-attachments/assets/6b3596bb-8613-4eef-b974-dd68335456e3" />
<img width="908" height="357" alt="Screenshot 2026-12-24 123400" src="https://github.com/user-attachments/assets/4b97cf4b-dab7-4a7e-a0cb-dc402e440471" />
<img width="807" height="181" alt="Screenshot 2026-12-24 124332" src="https://github.com/user-attachments/assets/8c74e6b8-f973-4aa6-be51-0cd5ca2dd3c4" />
<img width="1917" height="1078" alt="Screenshot 2026-12-24 142930" src="https://github.com/user-attachments/assets/a4884691-93cd-4870-bb32-470095d1d5dc" />
<img width="1917" height="1078" alt="Screenshot 2026-12-24 143846" src="https://github.com/user-attachments/assets/1657a7f4-a654-4219-a98d-33c1605a85b3" />
<img width="1407" height="448" alt="Screenshot 2026-12-24 145206" src="https://github.com/user-attachments/assets/a8f57129-ad6c-409c-9853-2fba6bb38420" />
<img width="1202" height="801" alt="Screenshot 2026-12-25 121212" src="https://github.com/user-attachments/assets/93f82e59-5f81-4898-a765-489a16b34c60" />


### Defensive Controls
- Quarantine emails with SPF/DKIM/DMARC failures or From/Return-Path/Reply-To mismatches.
- Block lookalike domains and defanged URLs; enforce phishing-resistant MFA.
- Decode/sandbox Base64 attachments and external ZIP files before delivery.

---



