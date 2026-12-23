# 🛡 THIR · SOC Shift Handover Report

| Field | Value |
|---|---|
| **Report Date** | 2026-12-23 |
| **Generated At** | 2026-12-23T18:25:55Z |
| **Shift Time** | 18:25 UTC |
| **Honeypot Status** | ✅ HEALTHY |
| **Source** | Cowrie SSH Honeypot · Oracle Cloud HA · Port 2222 |

---

## 📊 Executive Summary

| Metric | Value |
|---|---|
| Total Sessions Captured | **418** |
| Confirmed Threats | **381** |
| False Positives Filtered | **37** (8.8%) |
| Unique Attacker IPs | **233** |
| Countries of Origin | **45** |
| High Severity Cases | **279** |
| Medium Severity Cases | **0** |
| Low Severity Cases | **139** |
| Malware Samples Analyzed | **9** HIGH · **26** MED · 0 empty upload attempt(s) |

---

## 🔑 Credential Intelligence

| Metric | Value |
|---|---|
| Total Auth Attempts | **1925** |
| Unique Credential Pairs | **1739** |
| Unique Usernames | **438** |
| Unique Passwords | **1282** |
| Successful Auth Pairs | **1836** |

**Top Usernames:**

| Username | Attempts |
|---|---|
| `root` | 945 |
| `admin` | 118 |
| `ubuntu` | 38 |
| `pi` | 28 |
| `user` | 27 |

**Top Passwords:**

| Password | Attempts |
|---|---|
| `123456` | 77 |
| `123` | 41 |
| `1234` | 33 |
| `root` | 23 |
| `admin` | 21 |

**Top Credential Pairs:**

| Username | Password | Attempts |
|---|---|---|
| `admin` | `vivo12345` | 16 |
| `admin` | `admin` | 13 |
| `pi` | `abcd1234` | 12 |
| `admin` | `Admin@1234` | 11 |
| `test` | `test` | 11 |

**⚠️ Successful Auth Pairs (Priority — cross-reference with IR cases):**

| Username | Password | Source IP | Timestamp |
|---|---|---|---|
| `root` | `admin` | `114.247.65.66` | 2026-12-23T03:06:46 |
| `admin` | `admin` | `114.247.65.66` | 2026-12-23T03:06:48 |
| `root` | `xc3511` | `114.247.65.66` | 2026-12-23T03:06:55 |
| `admin` | `12345` | `114.247.65.66` | 2026-12-23T03:06:58 |
| `telecomadmin` | `admintelecom` | `114.247.65.66` | 2026-12-23T03:07:01 |
| `admin` | `` | `114.247.65.66` | 2026-12-23T03:07:03 |
| `root` | `12345` | `114.247.65.66` | 2026-12-23T03:07:06 |
| `admin` | `password` | `114.247.65.66` | 2026-12-23T03:07:09 |
| `user` | `user` | `114.247.65.66` | 2026-12-23T03:07:12 |
| `root` | `vizxv` | `114.247.65.66` | 2026-12-23T03:07:15 |
| `GET / HTTP/1.1` | `Host: 129.80.119.236:2323` | `106.75.2.46` | 2026-12-23T03:20:57 |
| `root` | `123456789#` | `43.156.136.47` | 2026-12-23T03:44:01 |
| `root` | `3n94SmtchTPE` | `43.156.136.47` | 2026-12-23T03:44:02 |
| `root` | `admin123456@` | `139.255.254.163` | 2026-12-23T04:06:32 |
| `root` | `A2p7sVu3yrIA` | `139.255.254.163` | 2026-12-23T04:06:33 |
| `root` | `xc3511` | `45.194.92.131` | 2026-12-23T04:17:29 |
| `root` | `---fuck_you----` | `154.213.191.88` | 2026-12-23T04:32:30 |
| `admin` | `admin` | `77.90.185.29` | 2026-12-23T04:36:26 |
| `admin` | `Admin@1234` | `77.90.185.29` | 2026-12-23T04:39:04 |
| `admin` | `vivo12345` | `77.90.185.29` | 2026-12-23T04:40:52 |
_… 1816 more successful pair(s) in credentials.json_

---

## 🖥 SSH Fingerprint Intelligence

| Metric | Value |
|---|---|
| Total Sessions Parsed | **418** |
| Sessions with Fingerprint | **29** |
| Unique HASSH Fingerprints | **29** |

**Client Family Distribution:**

| Client Family | Sessions |
|---|---|
| Go SSH scanner | 151 |
| OpenSSH | 110 |
| libssh | 17 |
| Unknown | 7 |
| Paramiko (Python) | 4 |

**⚠️ Botnet/Scanner KEX Signatures Detected:**

| HASSH | Signature | Sessions | IPs |
|---|---|---|---|
| `2ec37a7cc8da...` | Mirai/variant | 121 | 4 |
| `f02b0c462905...` | libssh-based | 105 | 100 |
| `16443846184e...` | Generic scanner | 6 | 5 |
| `7d01d047ace6...` | Mirai/variant | 6 | 1 |
| `03a80b21afa8...` | Modern SSH client | 5 | 2 |

**Top Fingerprints:**

| HASSH | Client | Sessions | IPs | Botnet Sig |
|---|---|---|---|---|
| `2ec37a7cc8da...` | Go SSH scanner | 121 | 4 | Mirai/variant |
| `f02b0c462905...` | OpenSSH | 105 | 100 | libssh-based |
| `95420f9d932d...` | libssh | 9 | 9 | — |
| `16443846184e...` | Go SSH scanner | 6 | 5 | Generic scanner |
| `7d01d047ace6...` | Go SSH scanner | 6 | 1 | Mirai/variant |
| `03a80b21afa8...` | libssh | 5 | 2 | Modern SSH client |
| `0a07365cc01f...` | Go SSH scanner | 4 | 2 | Generic scanner |
| `dd9bcf093c35...` | Unknown | 3 | 3 | Mirai/variant |

---

## ⚔️ Attack Campaign Intelligence

| Metric | Value |
|---|---|
| Total Command Clusters | **135** |
| Campaign Clusters | **1** |
| Highest Severity | **HIGH** |

**Active Campaigns:**

| Campaign | Severity | Sessions | IPs | TTPs |
|---|---|---|---|---|
| **mdrfckr SSH Key Injection** | 🔴 HIGH | 5 | 3 | `T1021.004, T1078, T1070, T1140` |

**🔴 HIGH · mdrfckr SSH Key Injection**

> Backdoor SSH key injection campaign. Wipes existing authorized_keys and injects attacker public key.

Representative commands:
```
cd ~; chattr -ia .ssh; lockr -ia .ssh
```
```
cd ~ && rm -rf .ssh && mkdir .ssh && echo "ssh-rsa AAAAB3NzaC1yc2EAAAABJQAAAQEArDp4cun2lhr4KUhBGE7VvAcwdli2a8dbnrTOrbMz1+5O73fcBOx8NVbUT0bUanUV9tJ2/9p7+vD0EpZ3Tz/+0kX34uAx1RV/75GVOmNx+9EuWOnvNoaJe0QXxziIg9eLBHpgLMuakb5+BgTFB+rKJAw9u9FSTDengvS8hX1kNFS4Mjux0hJOK8rvcEmPecjdySYMb66nylAKGwCEE6WEQHmd1mUPgHwGQ0hWCwsQk13yCGPK5w6hYp5zYkFnvlC8hGmd4Ww+u97k6pfTGTUbJk14ujvcD9iUKQTTWYYjIIu5PmUux5bsZ0R4WFwdIe6+i6rBLAsPKgAySVKPRK+oRw== mdrfckr">>.ssh/authorized_keys && chmod -R go= ~/.ssh && cd ~
```
Source IPs: `103.159.199.43`, `171.76.110.135`, `47.253.218.17`

---

## 🌐 ASN Cluster Intelligence

| Metric | Value |
|---|---|
| Total IPs Analysed | **233** |
| Unique ASNs | **88** |
| High-Risk ASNs | **61** |
| Anon Infrastructure ASNs | **0** |

**Top Attack ASNs:**

| ASN | Provider | IPs | Risk |
|---|---|---|---|
| `AS0` |  | 37 | HIGH |
| `AS45102` | Alibaba (US) Technology Co., Ltd. | 27 | HIGH |
| `AS14061` | DigitalOcean, LLC | 19 | HIGH |
| `AS398324` | Censys, Inc. | 10 | HIGH |
| `AS31898` | Oracle Corporation | 9 | HIGH |
| `AS135377` | UCLOUD INFORMATION TECHNOLOGY (HK) LIMITED | 6 | HIGH |
| `AS396982` | Google LLC | 6 | HIGH |
| `AS15169` | Google LLC | 5 | HIGH |

---

---

## 🚨 Priority Cases — Immediate Attention (273)

> Cases with auth success, command execution, or file downloads.
> Each requires individual review. Never grouped.

### 🔴 HIGH · IR-4782353ed7d6

| Field | Detail |
|---|---|
| **Source IP** | `106.75.2[.]46` |
| **First Seen** | 2026-12-23 03:20 |
| **Last Seen** | 2026-12-23 03:20 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `Accept: */*` |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-23 03:20:57` | `cowrie.session.connect` |
| `2026-12-23 03:20:57` | `cowrie.login.success` |
| `2026-12-23 03:20:57` | `cowrie.session.params` |
| `2026-12-23 03:20:57` | `cowrie.command.input` |
| `2026-12-23 03:20:57` | `cowrie.command.failed` |
| `2026-12-23 03:20:57` | `cowrie.command.input` |
| `2026-12-23 03:20:57` | `cowrie.log.closed` |
| `2026-12-23 03:20:57` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `106.75.2[.]46` to AbuseIPDB if not already reported
- [ ] Block `106.75.2[.]46` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-748b091f53c5

| Field | Detail |
|---|---|
| **Source IP** | `43.156.136[.]47` |
| **First Seen** | 2026-12-23 03:43 |
| **Last Seen** | 2026-12-23 03:44 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-23 03:43:59` | `cowrie.session.connect` |
| `2026-12-23 03:43:59` | `cowrie.client.version` |
| `2026-12-23 03:43:59` | `cowrie.client.kex` |
| `2026-12-23 03:44:01` | `cowrie.login.success` |
| `2026-12-23 03:44:02` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `43.156.136[.]47` to AbuseIPDB if not already reported
- [ ] Block `43.156.136[.]47` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-8868c33096f6

| Field | Detail |
|---|---|
| **Source IP** | `139.255.254[.]163` |
| **First Seen** | 2026-12-23 04:06 |
| **Last Seen** | 2026-12-23 04:06 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-23 04:06:30` | `cowrie.session.connect` |
| `2026-12-23 04:06:30` | `cowrie.client.version` |
| `2026-12-23 04:06:30` | `cowrie.client.kex` |
| `2026-12-23 04:06:32` | `cowrie.login.success` |
| `2026-12-23 04:06:34` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `139.255.254[.]163` to AbuseIPDB if not already reported
- [ ] Block `139.255.254[.]163` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-47ee295981bd

| Field | Detail |
|---|---|
| **Source IP** | `45.194.92[.]131` |
| **First Seen** | 2026-12-23 04:17 |
| **Last Seen** | 2026-12-23 04:17 |
| **Session Duration** | 5s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `echo QZ9$((3+4)), (3+4` |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-23 04:17:28` | `cowrie.session.connect` |
| `2026-12-23 04:17:29` | `cowrie.login.success` |
| `2026-12-23 04:17:29` | `cowrie.session.params` |
| `2026-12-23 04:17:29` | `cowrie.command.input` |
| `2026-12-23 04:17:29` | `cowrie.command.input` |
| `2026-12-23 04:17:33` | `cowrie.log.closed` |
| `2026-12-23 04:17:33` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `45.194.92[.]131` to AbuseIPDB if not already reported
- [ ] Block `45.194.92[.]131` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-e0d7f0df6705

| Field | Detail |
|---|---|
| **Source IP** | `154.213.191[.]88` |
| **First Seen** | 2026-12-23 04:32 |
| **Last Seen** | 2026-12-23 04:32 |
| **Session Duration** | 42s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `uname -s -m` |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-23 04:32:02` | `cowrie.session.connect` |
| `2026-12-23 04:32:06` | `cowrie.client.version` |
| `2026-12-23 04:32:06` | `cowrie.client.kex` |
| `2026-12-23 04:32:30` | `cowrie.login.success` |
| `2026-12-23 04:32:38` | `cowrie.session.params` |
| `2026-12-23 04:32:38` | `cowrie.command.input` |
| `2026-12-23 04:32:44` | `cowrie.log.closed` |
| `2026-12-23 04:32:44` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `154.213.191[.]88` to AbuseIPDB if not already reported
- [ ] Block `154.213.191[.]88` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-4f1e6a6b9808

| Field | Detail |
|---|---|
| **Source IP** | `77.90.185[.]29` |
| **First Seen** | 2026-12-23 04:36 |
| **Last Seen** | 2026-12-23 04:36 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-23 04:36:26` | `cowrie.session.connect` |
| `2026-12-23 04:36:26` | `cowrie.client.version` |
| `2026-12-23 04:36:26` | `cowrie.client.kex` |
| `2026-12-23 04:36:26` | `cowrie.login.success` |
| `2026-12-23 04:36:26` | `cowrie.direct-tcpip.request` |
| `2026-12-23 04:36:27` | `cowrie.direct-tcpip.ja4` |
| `2026-12-23 04:36:27` | `cowrie.direct-tcpip.data` |
| `2026-12-23 04:36:27` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `77.90.185[.]29` to AbuseIPDB if not already reported
- [ ] Block `77.90.185[.]29` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-c00fb56691fc

| Field | Detail |
|---|---|
| **Source IP** | `66.228.62[.]150` |
| **First Seen** | 2026-12-23 04:48 |
| **Last Seen** | 2026-12-23 04:48 |
| **Session Duration** | 2s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-23 04:48:51` | `cowrie.session.connect` |
| `2026-12-23 04:48:51` | `cowrie.login.success` |
| `2026-12-23 04:48:51` | `cowrie.session.params` |
| `2026-12-23 04:48:53` | `cowrie.log.closed` |
| `2026-12-23 04:48:53` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `66.228.62[.]150` to AbuseIPDB if not already reported
- [ ] Block `66.228.62[.]150` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-efe7adaff0ee

| Field | Detail |
|---|---|
| **Source IP** | `51.68.151[.]167` |
| **First Seen** | 2026-12-23 04:55 |
| **Last Seen** | 2026-12-23 04:55 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-23 04:55:31` | `cowrie.session.connect` |
| `2026-12-23 04:55:31` | `cowrie.client.version` |
| `2026-12-23 04:55:31` | `cowrie.client.kex` |
| `2026-12-23 04:55:32` | `cowrie.login.success` |
| `2026-12-23 04:55:33` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `51.68.151[.]167` to AbuseIPDB if not already reported
- [ ] Block `51.68.151[.]167` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-b81e675b0082

| Field | Detail |
|---|---|
| **Source IP** | `35.210.140[.]34` |
| **First Seen** | 2026-12-23 05:41 |
| **Last Seen** | 2026-12-23 05:42 |
| **Session Duration** | 2s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-23 05:41:58` | `cowrie.session.connect` |
| `2026-12-23 05:41:58` | `cowrie.client.version` |
| `2026-12-23 05:41:58` | `cowrie.client.kex` |
| `2026-12-23 05:42:00` | `cowrie.login.success` |
| `2026-12-23 05:42:00` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `35.210.140[.]34` to AbuseIPDB if not already reported
- [ ] Block `35.210.140[.]34` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-f1f9cf876c9b

| Field | Detail |
|---|---|
| **Source IP** | `45.79.207[.]110` |
| **First Seen** | 2026-12-23 05:44 |
| **Last Seen** | 2026-12-23 05:44 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `Accept: */*, Accept-Encoding: gzip, User-Agent: Mozilla/5.0 zgrab/0.x` |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-23 05:44:38` | `cowrie.session.connect` |
| `2026-12-23 05:44:38` | `cowrie.login.success` |
| `2026-12-23 05:44:39` | `cowrie.session.params` |
| `2026-12-23 05:44:39` | `cowrie.command.input` |
| `2026-12-23 05:44:39` | `cowrie.command.failed` |
| `2026-12-23 05:44:39` | `cowrie.command.input` |
| `2026-12-23 05:44:39` | `cowrie.command.failed` |
| `2026-12-23 05:44:39` | `cowrie.command.input` |
| `2026-12-23 05:44:39` | `cowrie.command.failed` |
| `2026-12-23 05:44:39` | `cowrie.command.input` |
| `2026-12-23 05:44:39` | `cowrie.log.closed` |
| `2026-12-23 05:44:39` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `45.79.207[.]110` to AbuseIPDB if not already reported
- [ ] Block `45.79.207[.]110` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-1e69e7072df1

| Field | Detail |
|---|---|
| **Source IP** | `66.228.53[.]46` |
| **First Seen** | 2026-12-23 05:52 |
| **Last Seen** | 2026-12-23 05:52 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `User-Agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 13_1) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/108.0.0[.]0 Safari/537.36, Accept: */*, Accept-Encoding: gzip` |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-23 05:52:56` | `cowrie.session.connect` |
| `2026-12-23 05:52:56` | `cowrie.login.success` |
| `2026-12-23 05:52:57` | `cowrie.session.params` |
| `2026-12-23 05:52:57` | `cowrie.command.input` |
| `2026-12-23 05:52:57` | `cowrie.command.input` |
| `2026-12-23 05:52:57` | `cowrie.command.failed` |
| `2026-12-23 05:52:57` | `cowrie.command.input` |
| `2026-12-23 05:52:57` | `cowrie.command.failed` |
| `2026-12-23 05:52:57` | `cowrie.command.input` |
| `2026-12-23 05:52:57` | `cowrie.log.closed` |
| `2026-12-23 05:52:57` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `66.228.53[.]46` to AbuseIPDB if not already reported
- [ ] Block `66.228.53[.]46` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-e9538bf018c4

| Field | Detail |
|---|---|
| **Source IP** | `45.194.92[.]131` |
| **First Seen** | 2026-12-23 06:41 |
| **Last Seen** | 2026-12-23 06:41 |
| **Session Duration** | 4s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `echo QZ9$((3+4)), (3+4` |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-23 06:41:15` | `cowrie.session.connect` |
| `2026-12-23 06:41:15` | `cowrie.login.success` |
| `2026-12-23 06:41:15` | `cowrie.session.params` |
| `2026-12-23 06:41:15` | `cowrie.command.input` |
| `2026-12-23 06:41:15` | `cowrie.command.input` |
| `2026-12-23 06:41:19` | `cowrie.log.closed` |
| `2026-12-23 06:41:19` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `45.194.92[.]131` to AbuseIPDB if not already reported
- [ ] Block `45.194.92[.]131` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-87c782b52c54

| Field | Detail |
|---|---|
| **Source IP** | `45.79.207[.]110` |
| **First Seen** | 2026-12-23 06:44 |
| **Last Seen** | 2026-12-23 06:44 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `Accept: */*, Accept-Encoding: gzip, User-Agent: Mozilla/5.0 zgrab/0.x` |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-23 06:44:21` | `cowrie.session.connect` |
| `2026-12-23 06:44:21` | `cowrie.login.success` |
| `2026-12-23 06:44:22` | `cowrie.session.params` |
| `2026-12-23 06:44:22` | `cowrie.command.input` |
| `2026-12-23 06:44:22` | `cowrie.command.failed` |
| `2026-12-23 06:44:22` | `cowrie.command.input` |
| `2026-12-23 06:44:22` | `cowrie.command.failed` |
| `2026-12-23 06:44:22` | `cowrie.command.input` |
| `2026-12-23 06:44:22` | `cowrie.command.failed` |
| `2026-12-23 06:44:22` | `cowrie.command.input` |
| `2026-12-23 06:44:23` | `cowrie.log.closed` |
| `2026-12-23 06:44:23` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `45.79.207[.]110` to AbuseIPDB if not already reported
- [ ] Block `45.79.207[.]110` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-8a407a3356bf

| Field | Detail |
|---|---|
| **Source IP** | `172.235.41[.]110` |
| **First Seen** | 2026-12-23 06:48 |
| **Last Seen** | 2026-12-23 06:48 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `User-Agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 13_1) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/108.0.0[.]0 Safari/537.36, Accept: */*, Accept-Encoding: gzip` |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-23 06:48:40` | `cowrie.session.connect` |
| `2026-12-23 06:48:40` | `cowrie.login.success` |
| `2026-12-23 06:48:41` | `cowrie.session.params` |
| `2026-12-23 06:48:41` | `cowrie.command.input` |
| `2026-12-23 06:48:41` | `cowrie.command.input` |
| `2026-12-23 06:48:41` | `cowrie.command.failed` |
| `2026-12-23 06:48:41` | `cowrie.command.input` |
| `2026-12-23 06:48:41` | `cowrie.command.failed` |
| `2026-12-23 06:48:41` | `cowrie.command.input` |
| `2026-12-23 06:48:41` | `cowrie.log.closed` |
| `2026-12-23 06:48:41` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `172.235.41[.]110` to AbuseIPDB if not already reported
- [ ] Block `172.235.41[.]110` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-3261ad3cbea5

| Field | Detail |
|---|---|
| **Source IP** | `77.90.185[.]29` |
| **First Seen** | 2026-12-23 07:11 |
| **Last Seen** | 2026-12-23 07:11 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-23 07:11:56` | `cowrie.session.connect` |
| `2026-12-23 07:11:56` | `cowrie.client.version` |
| `2026-12-23 07:11:56` | `cowrie.client.kex` |
| `2026-12-23 07:11:56` | `cowrie.login.success` |
| `2026-12-23 07:11:56` | `cowrie.direct-tcpip.request` |
| `2026-12-23 07:11:56` | `cowrie.direct-tcpip.ja4` |
| `2026-12-23 07:11:56` | `cowrie.direct-tcpip.data` |
| `2026-12-23 07:11:56` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `77.90.185[.]29` to AbuseIPDB if not already reported
- [ ] Block `77.90.185[.]29` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-52e1fc80b3ac

| Field | Detail |
|---|---|
| **Source IP** | `45.79.149[.]50` |
| **First Seen** | 2026-12-23 07:22 |
| **Last Seen** | 2026-12-23 07:22 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `User-Agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 13_1) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/108.0.0[.]0 Safari/537.36, Accept: */*, Accept-Encoding: gzip` |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-23 07:22:56` | `cowrie.session.connect` |
| `2026-12-23 07:22:56` | `cowrie.login.success` |
| `2026-12-23 07:22:57` | `cowrie.session.params` |
| `2026-12-23 07:22:57` | `cowrie.command.input` |
| `2026-12-23 07:22:57` | `cowrie.command.input` |
| `2026-12-23 07:22:57` | `cowrie.command.failed` |
| `2026-12-23 07:22:57` | `cowrie.command.input` |
| `2026-12-23 07:22:57` | `cowrie.command.failed` |
| `2026-12-23 07:22:57` | `cowrie.command.input` |
| `2026-12-23 07:22:57` | `cowrie.log.closed` |
| `2026-12-23 07:22:57` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `45.79.149[.]50` to AbuseIPDB if not already reported
- [ ] Block `45.79.149[.]50` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-2d626c508024

| Field | Detail |
|---|---|
| **Source IP** | `199.165.159[.]9` |
| **First Seen** | 2026-12-23 07:26 |
| **Last Seen** | 2026-12-23 07:26 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/110.0.0[.]0 Safari/537.36 Edg/110.0.1587.46, Accept: */*, Accept-Encoding: gzip` |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-23 07:26:57` | `cowrie.session.connect` |
| `2026-12-23 07:26:57` | `cowrie.login.success` |
| `2026-12-23 07:26:58` | `cowrie.session.params` |
| `2026-12-23 07:26:58` | `cowrie.command.input` |
| `2026-12-23 07:26:58` | `cowrie.command.input` |
| `2026-12-23 07:26:58` | `cowrie.command.failed` |
| `2026-12-23 07:26:58` | `cowrie.command.input` |
| `2026-12-23 07:26:58` | `cowrie.command.failed` |
| `2026-12-23 07:26:58` | `cowrie.command.input` |
| `2026-12-23 07:26:59` | `cowrie.log.closed` |
| `2026-12-23 07:26:59` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `199.165.159[.]9` to AbuseIPDB if not already reported
- [ ] Block `199.165.159[.]9` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-4f975d49382d

| Field | Detail |
|---|---|
| **Source IP** | `92.118.39[.]49` |
| **First Seen** | 2026-12-23 07:28 |
| **Last Seen** | 2026-12-23 07:28 |
| **Session Duration** | 22s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_a9dcee03f00552ee4a20fee910b660f1_small_control'"'"' '"'"'check_a9dcee03f00552ee4a20fee910b660f1'"'"'', printf '\n%s|%s\n' 'check_a9dcee03f00552ee4a20fee910b660f1_small_control' 'check_a9dcee03f00552ee4a20fee910b660f1', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_a9dcee03f00552ee4a20fee910b660f1_small_math'"'"' "$((614*481+29))"', (614*481+29, printf '\n%s|%s\n' 'check_a9dcee03f00552ee4a20fee910b660f1_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-23 07:28:34` | `cowrie.session.connect` |
| `2026-12-23 07:28:34` | `cowrie.client.version` |
| `2026-12-23 07:28:34` | `cowrie.client.kex` |
| `2026-12-23 07:28:35` | `cowrie.login.success` |
| `2026-12-23 07:28:37` | `cowrie.client.size` |
| `2026-12-23 07:28:51` | `cowrie.session.params` |
| `2026-12-23 07:28:53` | `cowrie.command.input` |
| `2026-12-23 07:28:53` | `cowrie.command.input` |
| `2026-12-23 07:28:53` | `cowrie.command.input` |
| `2026-12-23 07:28:53` | `cowrie.command.input` |
| `2026-12-23 07:28:53` | `cowrie.command.input` |
| `2026-12-23 07:28:53` | `cowrie.command.input` |
| `2026-12-23 07:28:53` | `cowrie.command.input` |
| `2026-12-23 07:28:53` | `cowrie.command.input` |
| `2026-12-23 07:28:53` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `92.118.39[.]49` to AbuseIPDB if not already reported
- [ ] Block `92.118.39[.]49` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-c436efd7cefe

| Field | Detail |
|---|---|
| **Source IP** | `92.118.39[.]49` |
| **First Seen** | 2026-12-23 07:31 |
| **Last Seen** | 2026-12-23 07:31 |
| **Session Duration** | 12s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-23 07:31:28` | `cowrie.session.connect` |
| `2026-12-23 07:31:30` | `cowrie.client.version` |
| `2026-12-23 07:31:30` | `cowrie.client.kex` |
| `2026-12-23 07:31:38` | `cowrie.login.success` |
| `2026-12-23 07:31:40` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `92.118.39[.]49` to AbuseIPDB if not already reported
- [ ] Block `92.118.39[.]49` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-8ae914581027

| Field | Detail |
|---|---|
| **Source IP** | `165.154.72[.]54` |
| **First Seen** | 2026-12-23 07:54 |
| **Last Seen** | 2026-12-23 07:54 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-23 07:54:13` | `cowrie.session.connect` |
| `2026-12-23 07:54:13` | `cowrie.client.version` |
| `2026-12-23 07:54:13` | `cowrie.client.kex` |
| `2026-12-23 07:54:15` | `cowrie.login.success` |
| `2026-12-23 07:54:17` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `165.154.72[.]54` to AbuseIPDB if not already reported
- [ ] Block `165.154.72[.]54` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-8b8f9fc1f48d

| Field | Detail |
|---|---|
| **Source IP** | `201.7.16[.]180` |
| **First Seen** | 2026-12-23 08:19 |
| **Last Seen** | 2026-12-23 08:19 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-23 08:19:07` | `cowrie.session.connect` |
| `2026-12-23 08:19:07` | `cowrie.client.version` |
| `2026-12-23 08:19:07` | `cowrie.client.kex` |
| `2026-12-23 08:19:08` | `cowrie.login.success` |
| `2026-12-23 08:19:10` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `201.7.16[.]180` to AbuseIPDB if not already reported
- [ ] Block `201.7.16[.]180` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-6f5cce093ac6

| Field | Detail |
|---|---|
| **Source IP** | `57.128.214[.]238` |
| **First Seen** | 2026-12-23 08:21 |
| **Last Seen** | 2026-12-23 08:21 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-23 08:21:20` | `cowrie.session.connect` |
| `2026-12-23 08:21:20` | `cowrie.client.version` |
| `2026-12-23 08:21:21` | `cowrie.client.kex` |
| `2026-12-23 08:21:21` | `cowrie.login.success` |
| `2026-12-23 08:21:22` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `57.128.214[.]238` to AbuseIPDB if not already reported
- [ ] Block `57.128.214[.]238` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-560181595e34

| Field | Detail |
|---|---|
| **Source IP** | `82.67.203[.]189` |
| **First Seen** | 2026-12-23 08:31 |
| **Last Seen** | 2026-12-23 08:31 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-23 08:31:09` | `cowrie.session.connect` |
| `2026-12-23 08:31:09` | `cowrie.client.version` |
| `2026-12-23 08:31:09` | `cowrie.client.kex` |
| `2026-12-23 08:31:10` | `cowrie.login.success` |
| `2026-12-23 08:31:10` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `82.67.203[.]189` to AbuseIPDB if not already reported
- [ ] Block `82.67.203[.]189` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-f17d8d79ef1c

| Field | Detail |
|---|---|
| **Source IP** | `179.62.216[.]38` |
| **First Seen** | 2026-12-23 08:32 |
| **Last Seen** | 2026-12-23 08:32 |
| **Session Duration** | 2s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-23 08:32:19` | `cowrie.session.connect` |
| `2026-12-23 08:32:19` | `cowrie.client.version` |
| `2026-12-23 08:32:19` | `cowrie.client.kex` |
| `2026-12-23 08:32:20` | `cowrie.login.success` |
| `2026-12-23 08:32:21` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `179.62.216[.]38` to AbuseIPDB if not already reported
- [ ] Block `179.62.216[.]38` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-2d404ba76851

| Field | Detail |
|---|---|
| **Source IP** | `171.76.110[.]135` |
| **First Seen** | 2026-12-23 08:42 |
| **Last Seen** | 2026-12-23 08:43 |
| **Session Duration** | 39s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `cd ~; chattr -ia .ssh; lockr -ia .ssh, cd ~ && rm -rf .ssh && mkdir .ssh && echo "ssh-rsa AAAAB3NzaC1yc2EAAAABJQAAAQEArDp4cun2lhr4KUhBGE7VvAcwdli2a8dbnrTOrbMz1+5O73fcBOx8NVbUT0bUanUV9tJ2/9p7+vD0EpZ3Tz/+0kX34uAx1RV/75GVOmNx+9EuWOnvNoaJe0QXxziIg9eLBHpgLMuakb5+BgTFB+rKJAw9u9FSTDengvS8hX1kNFS4Mjux0hJOK8rvcEmPecjdySYMb66nylAKGwCEE6WEQHmd1mUPgHwGQ0hWCwsQk13yCGPK5w6hYp5zYkFnvlC8hGmd4Ww+u97k6pfTGTUbJk14ujvcD9iUKQTTWYYjIIu5PmUux5bsZ0R4WFwdIe6+i6rBLAsPKgAySVKPRK+oRw== mdrfckr">>.ssh/authorized_keys && chmod -R go= ~/.ssh && cd ~` |
| **Download Attempts** | a8460f446be540410004b1a8db4083773fa46f7fe76fa84219c93daa1669f8f2 |
| **TTPs (MITRE)** | T1021.004 · T1078 · T1105 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-23 08:42:48` | `cowrie.session.connect` |
| `2026-12-23 08:42:48` | `cowrie.client.version` |
| `2026-12-23 08:42:48` | `cowrie.client.kex` |
| `2026-12-23 08:42:49` | `cowrie.login.success` |
| `2026-12-23 08:42:50` | `cowrie.session.params` |
| `2026-12-23 08:42:50` | `cowrie.command.input` |
| `2026-12-23 08:42:50` | `cowrie.command.failed` |
| `2026-12-23 08:42:50` | `cowrie.log.closed` |
| `2026-12-23 08:42:52` | `cowrie.session.params` |
| `2026-12-23 08:42:52` | `cowrie.command.input` |
| `2026-12-23 08:42:52` | `cowrie.session.file_download` |
| `2026-12-23 08:42:52` | `cowrie.log.closed` |
| `2026-12-23 08:43:27` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `171.76.110[.]135` to AbuseIPDB if not already reported
- [ ] Block `171.76.110[.]135` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Submit download hash(es) to VirusTotal
- [ ] Run Tool 31 malware analyzer on captured payload(s)
- [ ] Escalate to Tier 2 if pattern repeats next shift

### Additional priority cases (248) — compact view

| Case | Severity | Source IP | First Seen | Auth | Cmds | DL | TTPs |
|---|---|---|---|---|---|---|---|
| IR-574f158eb0da | HIGH | `171.76.110[.]135` | 2026-12-23 08:43 | Y | 0 | 0 | `T1078 · T1592` |
| IR-304beb2164b4 | HIGH | `92.118.39[.]56` | 2026-12-23 08:52 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-0b7c2738fc36 | HIGH | `92.118.39[.]56` | 2026-12-23 08:54 | Y | 0 | 0 | `T1078 · T1592` |
| IR-a231ee85a98d | HIGH | `222.222.168[.]9` | 2026-12-23 08:56 | Y | 0 | 0 | `T1078 · T1592` |
| IR-6627163acfb9 | HIGH | `182.44.22[.]221` | 2026-12-23 09:00 | Y | 0 | 0 | `T1078 · T1592` |
| IR-d8a878c2d039 | HIGH | `160.187.158[.]119` | 2026-12-23 09:01 | Y | 0 | 0 | `T1078 · T1592` |
| IR-fa7262387cc9 | HIGH | `45.194.92[.]131` | 2026-12-23 09:03 | Y | 2 | 0 | `T1078` |
| IR-724ec61dcb1a | HIGH | `182.93.86[.]133` | 2026-12-23 09:29 | Y | 0 | 0 | `T1078 · T1592` |
| IR-82fc843dcbc9 | HIGH | `43.167.179[.]156` | 2026-12-23 09:29 | Y | 0 | 0 | `T1078 · T1592` |
| IR-6fbb97528d6f | HIGH | `94.231.188[.]154` | 2026-12-23 09:30 | Y | 0 | 0 | `T1078 · T1592` |
| IR-ba6b7c528a9a | HIGH | `77.90.185[.]29` | 2026-12-23 09:32 | Y | 0 | 0 | `T1078 · T1592` |
| IR-fd441c54528f | HIGH | `50.6.197[.]187` | 2026-12-23 09:32 | Y | 0 | 0 | `T1078 · T1592` |
| IR-46cfeef0cc09 | HIGH | `8.222.184[.]104` | 2026-12-23 09:35 | Y | 0 | 0 | `T1078 · T1592` |
| IR-a9e3176c2119 | HIGH | `159.203.161[.]10` | 2026-12-23 09:38 | Y | 0 | 0 | `T1078 · T1592` |
| IR-3d6c1384bd4d | HIGH | `196.204.23[.]10` | 2026-12-23 09:43 | Y | 0 | 0 | `T1078 · T1592` |
| IR-667ed9d5f4e7 | HIGH | `175.195.238[.]137` | 2026-12-23 09:52 | Y | 4 | 0 | `T1078` |
| IR-05941c6750b7 | HIGH | `175.195.238[.]137` | 2026-12-23 09:53 | Y | 6 | 0 | `T1078` |
| IR-df509a8cde43 | HIGH | `45.195.221[.]26` | 2026-12-23 10:00 | Y | 0 | 0 | `T1078 · T1592` |
| IR-25d87d71a192 | HIGH | `122.51.81[.]186` | 2026-12-23 10:07 | Y | 0 | 0 | `T1078 · T1592` |
| IR-1945382396ad | HIGH | `164.90.210[.]8` | 2026-12-23 10:09 | Y | 0 | 0 | `T1078 · T1592` |
| IR-41a43132b5cf | HIGH | `8.219.176[.]94` | 2026-12-23 10:14 | Y | 0 | 0 | `T1078 · T1592` |
| IR-e197829c06bd | HIGH | `8.210.13[.]128` | 2026-12-23 10:18 | Y | 0 | 0 | `T1078 · T1592` |
| IR-2e15e82cb3f0 | HIGH | `137.184.76[.]77` | 2026-12-23 10:20 | Y | 0 | 0 | `T1078 · T1592` |
| IR-367e0b52c60a | HIGH | `143.198.69[.]230` | 2026-12-23 10:20 | Y | 0 | 0 | `T1078 · T1592` |
| IR-84a243ca30aa | HIGH | `1.244.186[.]45` | 2026-12-23 10:26 | Y | 0 | 0 | `T1078 · T1592` |
| IR-a42fccc447aa | HIGH | `35.210.225[.]233` | 2026-12-23 10:40 | Y | 2 | 0 | `T1078` |
| IR-e2cbb4f1b805 | HIGH | `35.210.225[.]233` | 2026-12-23 10:40 | Y | 1 | 0 | `T1078` |
| IR-a905862e8b41 | HIGH | `35.210.225[.]233` | 2026-12-23 10:40 | Y | 2 | 0 | `T1078` |
| IR-1c77aaeab4fb | HIGH | `35.210.225[.]233` | 2026-12-23 10:40 | Y | 0 | 0 | `T1078` |
| IR-2e1383f620cd | HIGH | `35.210.225[.]233` | 2026-12-23 10:40 | Y | 13 | 0 | `T1078` |
| IR-6f4b36a5a05a | HIGH | `35.210.225[.]233` | 2026-12-23 10:40 | Y | 1 | 0 | `T1078` |
| IR-1fe5471faffb | HIGH | `43.143.254[.]118` | 2026-12-23 10:42 | Y | 0 | 0 | `T1078 · T1592` |
| IR-8dd3f720f229 | HIGH | `50.6.205[.]189` | 2026-12-23 10:48 | Y | 0 | 0 | `T1078 · T1592` |
| IR-c05bbd079049 | HIGH | `35.206.172[.]81` | 2026-12-23 10:54 | Y | 2 | 0 | `T1078` |
| IR-607b89b81468 | HIGH | `118.107.139[.]224` | 2026-12-23 10:55 | Y | 0 | 0 | `T1078 · T1592` |
| IR-37df306f46e9 | HIGH | `47.236.30[.]177` | 2026-12-23 10:56 | Y | 0 | 0 | `T1078 · T1592` |
| IR-991b376d114c | HIGH | `123.58.213[.]128` | 2026-12-23 10:57 | Y | 0 | 0 | `T1078 · T1592` |
| IR-b1e69c827aae | HIGH | `89.252.190[.]249` | 2026-12-23 10:58 | Y | 0 | 0 | `T1078 · T1592` |
| IR-3837386b930d | HIGH | `103.67.162[.]139` | 2026-12-23 10:58 | Y | 0 | 0 | `T1078 · T1592` |
| IR-133dc821c8da | HIGH | `8.222.184[.]104` | 2026-12-23 11:06 | Y | 0 | 0 | `T1078 · T1592` |
| IR-e82a36cad9e6 | HIGH | `35.210.115[.]86` | 2026-12-23 11:19 | Y | 2 | 0 | `T1078` |
| IR-7c81989a3b85 | HIGH | `45.194.92[.]131` | 2026-12-23 11:25 | Y | 2 | 0 | `T1078` |
| IR-40af51164521 | HIGH | `103.159.199[.]43` | 2026-12-23 11:38 | Y | 2 | 1 | `T1021.004 · T1078 · T1105` |
| IR-33edf747ec52 | HIGH | `103.159.199[.]43` | 2026-12-23 11:38 | Y | 0 | 0 | `T1078 · T1592` |
| IR-5cb89ef23639 | HIGH | `43.133.29[.]112` | 2026-12-23 11:49 | Y | 0 | 0 | `T1078 · T1592` |
| IR-2b3d2e547a9c | HIGH | `101.36.116[.]204` | 2026-12-23 11:50 | Y | 0 | 0 | `T1078 · T1592` |
| IR-10860bca6302 | HIGH | `77.90.185[.]29` | 2026-12-23 12:03 | Y | 0 | 0 | `T1078 · T1592` |
| IR-799de726d605 | HIGH | `144.22.238[.]238` | 2026-12-23 12:07 | Y | 0 | 0 | `T1078 · T1592` |
| IR-f0b3d2f313dd | HIGH | `195.178.110[.]232` | 2026-12-23 12:07 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-851ecb355093 | HIGH | `195.178.110[.]232` | 2026-12-23 12:09 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-1a8ca2befed9 | HIGH | `195.178.110[.]232` | 2026-12-23 12:11 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-48af6263ae9c | HIGH | `195.178.110[.]232` | 2026-12-23 12:12 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-41835bc96f73 | HIGH | `195.178.110[.]232` | 2026-12-23 12:14 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-73c315f8d2ce | HIGH | `181.188.176[.]242` | 2026-12-23 12:14 | Y | 0 | 0 | `T1078 · T1592` |
| IR-c39ae193fc63 | HIGH | `195.178.110[.]232` | 2026-12-23 12:15 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-7a4f9308c362 | HIGH | `45.187.121[.]38` | 2026-12-23 12:16 | Y | 0 | 0 | `T1078 · T1592` |
| IR-ca73e9b93442 | HIGH | `77.239.124[.]227` | 2026-12-23 12:18 | Y | 1 | 0 | `T1078 · T1592` |
| IR-4fed149c747c | HIGH | `195.178.110[.]232` | 2026-12-23 12:18 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-78c289a1fc7c | HIGH | `195.178.110[.]232` | 2026-12-23 12:19 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-95136cc733d3 | HIGH | `195.178.110[.]232` | 2026-12-23 12:21 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-03a758c429f2 | HIGH | `195.178.110[.]232` | 2026-12-23 12:22 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-434c1756a3e3 | HIGH | `195.178.110[.]232` | 2026-12-23 12:24 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-52704f8c1490 | HIGH | `195.178.110[.]232` | 2026-12-23 12:25 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-708773566cac | HIGH | `195.178.110[.]232` | 2026-12-23 12:27 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-5fd69e902b22 | HIGH | `195.178.110[.]232` | 2026-12-23 12:28 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-763d33473a5d | HIGH | `195.178.110[.]232` | 2026-12-23 12:30 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-74b849aa5bbd | HIGH | `195.178.110[.]232` | 2026-12-23 12:31 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-3f94d076802d | HIGH | `195.178.110[.]232` | 2026-12-23 12:33 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-f214404ee54d | HIGH | `195.178.110[.]232` | 2026-12-23 12:34 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-dad6da09d695 | HIGH | `195.178.110[.]232` | 2026-12-23 12:36 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-b0af77c0f25e | HIGH | `8.138.109[.]97` | 2026-12-23 12:36 | Y | 0 | 0 | `T1078 · T1592` |
| IR-994d4c0b2784 | HIGH | `195.178.110[.]232` | 2026-12-23 12:37 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-41786f84f53b | HIGH | `195.178.110[.]232` | 2026-12-23 12:38 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-addfe2533e1f | HIGH | `195.178.110[.]232` | 2026-12-23 12:40 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-9843c23f2fbf | HIGH | `23.97.195[.]150` | 2026-12-23 12:40 | Y | 0 | 0 | `T1078 · T1592` |
| IR-5da95f4ce7d0 | HIGH | `195.178.110[.]232` | 2026-12-23 12:41 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-316851a4b4d4 | HIGH | `45.191.132[.]3` | 2026-12-23 12:42 | Y | 0 | 0 | `T1078 · T1592` |
| IR-bf75336ba3d0 | HIGH | `203.192.221[.]3` | 2026-12-23 12:42 | Y | 0 | 0 | `T1078 · T1592` |
| IR-4c5b6252be47 | HIGH | `47.236.191[.]76` | 2026-12-23 12:43 | Y | 0 | 0 | `T1078 · T1592` |
| IR-3dd6b1dbce40 | HIGH | `195.178.110[.]232` | 2026-12-23 12:43 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-e8df9c52837b | HIGH | `195.178.110[.]232` | 2026-12-23 12:44 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-2aeb73261578 | HIGH | `165.227.221[.]108` | 2026-12-23 12:45 | Y | 0 | 0 | `T1078 · T1592` |
| IR-0fed674d3ede | HIGH | `195.178.110[.]232` | 2026-12-23 12:46 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-115de08754f7 | HIGH | `47.237.95[.]211` | 2026-12-23 12:46 | Y | 0 | 0 | `T1078 · T1592` |
| IR-d9dbc2cd6a7c | HIGH | `35.210.61[.]208` | 2026-12-23 12:46 | Y | 0 | 0 | `T1078 · T1592` |
| IR-fe1a939bd811 | HIGH | `195.178.110[.]232` | 2026-12-23 12:47 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-ec0abb59f2a6 | HIGH | `195.178.110[.]232` | 2026-12-23 12:49 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-cae1c3ba1cfa | HIGH | `157.230.48[.]76` | 2026-12-23 12:49 | Y | 1 | 0 | `T1078 · T1592` |
| IR-56b7da6efe87 | HIGH | `195.178.110[.]232` | 2026-12-23 12:50 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-a8f046f0e1ee | HIGH | `67.205.177[.]222` | 2026-12-23 12:51 | Y | 0 | 0 | `T1078 · T1592` |
| IR-1030671aa282 | HIGH | `195.178.110[.]232` | 2026-12-23 12:51 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-0e0e9343fedc | HIGH | `43.134.230[.]165` | 2026-12-23 12:52 | Y | 0 | 0 | `T1078 · T1592` |
| IR-fd5481fe83e3 | HIGH | `195.178.110[.]232` | 2026-12-23 12:53 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-91bc0f0f468c | HIGH | `195.178.110[.]232` | 2026-12-23 12:54 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-709be07c7e5a | HIGH | `195.178.110[.]232` | 2026-12-23 12:56 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-c11d5a4784f6 | HIGH | `195.178.110[.]232` | 2026-12-23 12:57 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-a225810a2452 | HIGH | `8.219.74[.]35` | 2026-12-23 12:58 | Y | 0 | 0 | `T1078 · T1592` |
| IR-a7e43a702572 | HIGH | `195.178.110[.]232` | 2026-12-23 12:58 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-d46357940f0e | HIGH | `47.236.207[.]218` | 2026-12-23 12:59 | Y | 0 | 0 | `T1078 · T1592` |
| IR-f2c665e09150 | HIGH | `195.178.110[.]232` | 2026-12-23 13:00 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
_… 148 more priority case(s) in ir_cases.json_

---

## 📡 Reconnaissance Activity — Grouped by Source IP

> Repeated connect/close sessions with no auth success, commands, or downloads.
> Grouped within a 120-minute window per IP to reduce noise.

| IP | Sessions | First Seen | Last Seen | Duration | Login Attempts | TTPs | Severity |
|---|---|---|---|---|---|---|---|
| `186.195.16[.]41` | **5** | 2026-12-23 03:51 | 2026-12-23 10:05 | 7m | 0 | `T1592` | 🟢 LOW |
| `104.238.118[.]239` | **2** | 2026-12-23 03:12 | 2026-12-23 04:57 | 1m | 0 | `T1592` | 🟢 LOW |
| `186.195.16[.]41` | **2** | 2026-12-23 14:57 | 2026-12-23 16:16 | 3m | 0 | `T1592` | 🟢 LOW |
| `101.66.165[.]103` | 1 | 2026-12-23 06:21 | 2026-12-23 06:21 | 0s | 0 | `T1592` | 🟢 LOW |
| `103.159.199[.]43` | 1 | 2026-12-23 11:38 | 2026-12-23 11:38 | 1s | 0 | `T1592` | 🟢 LOW |
| `104.238.118[.]239` | 1 | 2026-12-23 10:56 | 2026-12-23 10:58 | 120s | 0 | `T1592` | 🟢 LOW |
| `115.191.0[.]111` | 1 | 2026-12-23 07:34 | 2026-12-23 07:34 | 8s | 0 | `T1592` | 🟢 LOW |
| `118.26.110[.]171` | 1 | 2026-12-23 14:32 | 2026-12-23 14:32 | 0s | 0 | `T1592` | 🟢 LOW |
| `120.26.83[.]180` | 1 | 2026-12-23 13:59 | 2026-12-23 13:59 | 0s | 0 | `T1592` | 🟢 LOW |
| `14.103.117[.]75` | 1 | 2026-12-23 16:28 | 2026-12-23 16:30 | 120s | 0 | `T1592` | 🟢 LOW |
| `14.103.41[.]249` | 1 | 2026-12-23 14:12 | 2026-12-23 14:14 | 120s | 0 | `T1592` | 🟢 LOW |
| `151.243.11[.]177` | 1 | 2026-12-23 04:43 | 2026-12-23 04:43 | 3s | 0 | `T1592` | 🟢 LOW |
| `151.243.11[.]188` | 1 | 2026-12-23 12:12 | 2026-12-23 12:12 | 3s | 0 | `T1592` | 🟢 LOW |
| `152.32.180[.]86` | 1 | 2026-12-23 03:49 | 2026-12-23 03:49 | 0s | 0 | `T1592` | 🟢 LOW |
| `152.89.168[.]220` | 1 | 2026-12-23 11:30 | 2026-12-23 11:31 | 31s | 0 | `T1592` | 🟢 LOW |
| `154.213.191[.]88` | 1 | 2026-12-23 04:31 | 2026-12-23 04:32 | 4s | 0 | `T1592` | 🟢 LOW |
| `157.230.48[.]76` | 1 | 2026-12-23 12:49 | 2026-12-23 12:49 | 3s | 0 | `T1592` | 🟢 LOW |
| `159.89.8[.]87` | 1 | 2026-12-23 15:40 | 2026-12-23 15:40 | 0s | 0 | `T1592` | 🟢 LOW |
| `167.172.169[.]152` | 1 | 2026-12-23 16:35 | 2026-12-23 16:35 | 0s | 0 | `T1592` | 🟢 LOW |
| `172.235.41[.]110` | 1 | 2026-12-23 06:48 | 2026-12-23 06:48 | 0s | 0 | `T1592` | 🟢 LOW |
| `172.236.228[.]111` | 1 | 2026-12-23 07:08 | 2026-12-23 07:08 | 0s | 0 | `T1592` | 🟢 LOW |
| `172.58.24[.]99` | 1 | 2026-12-23 06:38 | 2026-12-23 06:38 | 0s | 0 | `T1592` | 🟢 LOW |
| `18.116.101[.]220` | 1 | 2026-12-23 04:17 | 2026-12-23 04:17 | 0s | 0 | `T1592` | 🟢 LOW |
| `18.218.118[.]203` | 1 | 2026-12-23 08:49 | 2026-12-23 08:49 | 9s | 0 | `T1592` | 🟢 LOW |
| `181.188.176[.]242` | 1 | 2026-12-23 12:14 | 2026-12-23 12:14 | 0s | 0 | `T1592` | 🟢 LOW |
| `182.44.22[.]221` | 1 | 2026-12-23 09:00 | 2026-12-23 09:02 | 120s | 0 | `T1592` | 🟢 LOW |
| `184.105.139[.]68` | 1 | 2026-12-23 09:30 | 2026-12-23 09:30 | 0s | 0 | `T1592` | 🟢 LOW |
| `185.107.80[.]93` | 1 | 2026-12-23 13:22 | 2026-12-23 13:22 | 0s | 0 | `T1592` | 🟢 LOW |
| `185.197.182[.]108` | 1 | 2026-12-23 08:02 | 2026-12-23 08:02 | 0s | 0 | `T1592` | 🟢 LOW |
| `185.247.137[.]76` | 1 | 2026-12-23 03:24 | 2026-12-23 03:24 | 0s | 0 | `T1592` | 🟢 LOW |
| `186.195.16[.]41` | 1 | 2026-12-23 12:18 | 2026-12-23 12:20 | 120s | 0 | `T1592` | 🟢 LOW |
| `192.248.150[.]180` | 1 | 2026-12-23 05:51 | 2026-12-23 05:51 | 0s | 0 | `T1592` | 🟢 LOW |
| `195.178.110[.]232` | 1 | 2026-12-23 12:17 | 2026-12-23 12:17 | 4s | 1 | `T1110.001 · T1592` | 🟢 LOW |
| `195.239.40[.]213` | 1 | 2026-12-23 10:56 | 2026-12-23 10:58 | 120s | 0 | `T1592` | 🟢 LOW |
| `195.96.139[.]190` | 1 | 2026-12-23 11:20 | 2026-12-23 11:20 | 2s | 0 | `T1592` | 🟢 LOW |
| `197.158.15[.]121` | 1 | 2026-12-23 05:30 | 2026-12-23 05:30 | 10s | 0 | `T1592` | 🟢 LOW |
| `198.163.193[.]131` | 1 | 2026-12-23 14:49 | 2026-12-23 14:49 | 0s | 0 | `T1592` | 🟢 LOW |
| `20.9.36[.]57` | 1 | 2026-12-23 04:52 | 2026-12-23 04:53 | 38s | 0 | `T1592` | 🟢 LOW |
| `200.138.46[.]55` | 1 | 2026-12-23 11:53 | 2026-12-23 11:53 | 0s | 0 | `T1592` | 🟢 LOW |
| `201.163.171[.]158` | 1 | 2026-12-23 12:48 | 2026-12-23 12:48 | 0s | 0 | `T1592` | 🟢 LOW |
| `206.81.26[.]231` | 1 | 2026-12-23 15:40 | 2026-12-23 15:40 | 20s | 0 | `T1592` | 🟢 LOW |
| `209.38.232[.]66` | 1 | 2026-12-23 16:35 | 2026-12-23 16:35 | 20s | 0 | `T1592` | 🟢 LOW |
| `3.129.187[.]38` | 1 | 2026-12-23 03:08 | 2026-12-23 03:08 | 0s | 0 | `T1592` | 🟢 LOW |
| `31.14.32[.]6` | 1 | 2026-12-23 12:07 | 2026-12-23 12:07 | 0s | 0 | `T1592` | 🟢 LOW |
| `32.192.74[.]252` | 1 | 2026-12-23 07:56 | 2026-12-23 07:56 | 2s | 0 | `T1592` | 🟢 LOW |
| `35.206.172[.]81` | 1 | 2026-12-23 10:53 | 2026-12-23 10:53 | 0s | 0 | `T1592` | 🟢 LOW |
| `35.206.182[.]187` | 1 | 2026-12-23 05:52 | 2026-12-23 05:52 | 0s | 0 | `T1592` | 🟢 LOW |
| `35.210.115[.]86` | 1 | 2026-12-23 11:18 | 2026-12-23 11:18 | 0s | 0 | `T1592` | 🟢 LOW |
| `35.210.140[.]34` | 1 | 2026-12-23 05:41 | 2026-12-23 05:42 | 2s | 0 | `T1592` | 🟢 LOW |
| `35.210.225[.]233` | 1 | 2026-12-23 10:40 | 2026-12-23 10:40 | 0s | 0 | `T1592` | 🟢 LOW |
| `35.237.89[.]18` | 1 | 2026-12-23 16:41 | 2026-12-23 16:41 | 0s | 0 | `T1592` | 🟢 LOW |
| `36.136.66[.]44` | 1 | 2026-12-23 16:02 | 2026-12-23 16:04 | 120s | 0 | `T1592` | 🟢 LOW |
| `38.248.130[.]58` | 1 | 2026-12-23 12:47 | 2026-12-23 12:47 | 0s | 0 | `T1592` | 🟢 LOW |
| `40.80.204[.]123` | 1 | 2026-12-23 07:55 | 2026-12-23 07:56 | 9s | 0 | `T1592` | 🟢 LOW |
| `44.220.188[.]240` | 1 | 2026-12-23 12:01 | 2026-12-23 12:01 | 5s | 0 | `T1592` | 🟢 LOW |
| `45.135.193[.]215` | 1 | 2026-12-23 08:19 | 2026-12-23 08:19 | 0s | 0 | `T1592` | 🟢 LOW |
| `45.148.10[.]61` | 1 | 2026-12-23 04:30 | 2026-12-23 04:30 | 0s | 0 | `T1592` | 🟢 LOW |
| `45.148.10[.]61` | 1 | 2026-12-23 06:37 | 2026-12-23 06:37 | 0s | 0 | `T1592` | 🟢 LOW |
| `45.148.10[.]61` | 1 | 2026-12-23 12:04 | 2026-12-23 12:04 | 0s | 0 | `T1592` | 🟢 LOW |
| `45.148.10[.]61` | 1 | 2026-12-23 14:26 | 2026-12-23 14:26 | 0s | 0 | `T1592` | 🟢 LOW |
| `45.187.121[.]38` | 1 | 2026-12-23 12:16 | 2026-12-23 12:16 | 0s | 0 | `T1592` | 🟢 LOW |
| `45.79.149[.]50` | 1 | 2026-12-23 07:22 | 2026-12-23 07:22 | 0s | 0 | `T1592` | 🟢 LOW |
| `5.79.208[.]51` | 1 | 2026-12-23 07:41 | 2026-12-23 07:41 | 0s | 0 | `T1592` | 🟢 LOW |
| `64.227.90[.]185` | 1 | 2026-12-23 10:32 | 2026-12-23 10:32 | 0s | 0 | `T1592` | 🟢 LOW |
| `64.227.90[.]185` | 1 | 2026-12-23 13:58 | 2026-12-23 13:58 | 0s | 0 | `T1592` | 🟢 LOW |
| `64.62.197[.]137` | 1 | 2026-12-23 05:16 | 2026-12-23 05:16 | 2s | 0 | `T1592` | 🟢 LOW |
| `64.62.197[.]17` | 1 | 2026-12-23 06:31 | 2026-12-23 06:31 | 2s | 0 | `T1592` | 🟢 LOW |
| `65.49.1[.]142` | 1 | 2026-12-23 09:29 | 2026-12-23 09:29 | 0s | 0 | `T1592` | 🟢 LOW |
| `66.132.159[.]70` | 1 | 2026-12-23 12:52 | 2026-12-23 12:52 | 15s | 0 | `T1592` | 🟢 LOW |
| `66.132.172[.]135` | 1 | 2026-12-23 08:46 | 2026-12-23 08:46 | 15s | 0 | `T1592` | 🟢 LOW |
| `66.132.172[.]209` | 1 | 2026-12-23 08:48 | 2026-12-23 08:48 | 14s | 0 | `T1592` | 🟢 LOW |
| `66.132.172[.]209` | 1 | 2026-12-23 15:46 | 2026-12-23 15:46 | 1s | 0 | `T1592` | 🟢 LOW |
| `66.132.172[.]211` | 1 | 2026-12-23 12:53 | 2026-12-23 12:53 | 15s | 0 | `T1592` | 🟢 LOW |
| `66.132.172[.]220` | 1 | 2026-12-23 12:53 | 2026-12-23 12:53 | 15s | 0 | `T1592` | 🟢 LOW |
| `66.132.186[.]178` | 1 | 2026-12-23 08:46 | 2026-12-23 08:47 | 13s | 0 | `T1592` | 🟢 LOW |
| `66.132.195[.]106` | 1 | 2026-12-23 07:49 | 2026-12-23 07:49 | 1s | 0 | `T1592` | 🟢 LOW |
| `66.132.195[.]231` | 1 | 2026-12-23 12:53 | 2026-12-23 12:53 | 14s | 0 | `T1592` | 🟢 LOW |
| `66.132.195[.]33` | 1 | 2026-12-23 08:47 | 2026-12-23 08:47 | 14s | 0 | `T1592` | 🟢 LOW |
| `66.132.195[.]67` | 1 | 2026-12-23 12:51 | 2026-12-23 12:52 | 14s | 0 | `T1592` | 🟢 LOW |
| `66.132.195[.]69` | 1 | 2026-12-23 14:47 | 2026-12-23 14:47 | 5s | 0 | `T1592` | 🟢 LOW |
| `66.228.53[.]46` | 1 | 2026-12-23 05:52 | 2026-12-23 05:52 | 0s | 0 | `T1592` | 🟢 LOW |
| `66.228.62[.]150` | 1 | 2026-12-23 06:45 | 2026-12-23 06:45 | 0s | 0 | `T1592` | 🟢 LOW |
| `66.240.219[.]146` | 1 | 2026-12-23 12:28 | 2026-12-23 12:28 | 0s | 0 | `T1592` | 🟢 LOW |
| `66.240.236[.]119` | 1 | 2026-12-23 07:43 | 2026-12-23 07:43 | 0s | 0 | `T1592` | 🟢 LOW |
| `73.93.99[.]249` | 1 | 2026-12-23 14:53 | 2026-12-23 14:53 | 0s | 0 | `T1592` | 🟢 LOW |
| `75.63.10[.]67` | 1 | 2026-12-23 05:38 | 2026-12-23 05:38 | 0s | 0 | `T1592` | 🟢 LOW |
| `76.39.164[.]107` | 1 | 2026-12-23 16:25 | 2026-12-23 16:25 | 13s | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]130` | 1 | 2026-12-23 05:08 | 2026-12-23 05:08 | 0s | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]130` | 1 | 2026-12-23 09:01 | 2026-12-23 09:01 | 0s | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]227` | 1 | 2026-12-23 12:17 | 2026-12-23 12:17 | 8s | 0 | `T1592` | 🟢 LOW |
| `8.216.5[.]132` | 1 | 2026-12-23 12:11 | 2026-12-23 12:11 | 0s | 0 | `T1592` | 🟢 LOW |
| `80.87.206[.]221` | 1 | 2026-12-23 09:52 | 2026-12-23 09:52 | 0s | 0 | `T1592` | 🟢 LOW |
| `85.155.15[.]188` | 1 | 2026-12-23 09:30 | 2026-12-23 09:30 | 10s | 0 | `T1592` | 🟢 LOW |
| `85.217.149[.]51` | 1 | 2026-12-23 08:03 | 2026-12-23 08:03 | 0s | 0 | `T1592` | 🟢 LOW |
| `86.38.187[.]98` | 1 | 2026-12-23 06:31 | 2026-12-23 06:31 | 0s | 0 | `T1592` | 🟢 LOW |
| `87.236.176[.]103` | 1 | 2026-12-23 07:46 | 2026-12-23 07:46 | 2s | 0 | `T1592` | 🟢 LOW |
| `91.212.68[.]172` | 1 | 2026-12-23 07:25 | 2026-12-23 07:25 | 13s | 0 | `T1592` | 🟢 LOW |
| `91.214.208[.]244` | 1 | 2026-12-23 06:47 | 2026-12-23 06:47 | 0s | 0 | `T1592` | 🟢 LOW |
| `91.225.162[.]97` | 1 | 2026-12-23 08:34 | 2026-12-23 08:34 | 12s | 0 | `T1592` | 🟢 LOW |
| `92.118.39[.]49` | 1 | 2026-12-23 07:15 | 2026-12-23 07:15 | 0s | 0 | `T1592` | 🟢 LOW |
| `92.118.39[.]56` | 1 | 2026-12-23 08:38 | 2026-12-23 08:38 | 0s | 0 | `T1592` | 🟢 LOW |
| `92.118.39[.]78` | 1 | 2026-12-23 15:20 | 2026-12-23 15:21 | 9s | 0 | `T1592` | 🟢 LOW |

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
| `45.172.144[.]64` | BR | Devanir Augusto Fontes | **100** ⚠️ | 33 |
| `157.230.48[.]76` | US | DigitalOcean, LLC | **100** ⚠️ | 16 |
| `197.158.15[.]121` | MZ | TMCEL - Moçambique Telecom, SA | **100** ⚠️ | 0 |
| `152.89.168[.]220` | IT | Cinzia Tocci trading as Lumanex Srl | **100** ⚠️ | 50 |
| `66.132.172[.]209` | US | Censys, Inc. | **100** ⚠️ | 50 |
| `118.26.110[.]171` | SG | UCLOUD INFORMATION TECHNOLOGY (HK) LIMITED | **100** ⚠️ | 50 |
| `18.218.118[.]203` | US | Amazon Technologies Inc. | **100** ⚠️ | 50 |
| `66.132.186[.]178` | US | Censys, Inc. | **100** ⚠️ | 50 |
| `184.105.139[.]68` | US | The Shadowserver Foundation, Inc. | **100** ⚠️ | 0 |
| `66.132.195[.]33` | US | Censys, Inc. | **100** ⚠️ | 50 |

---

## 🎯 Top TTPs Observed (MITRE ATT&CK)

| TTP ID | Count |
|---|---|
| [T1592](https://attack.mitre.org/techniques/T1592) | 291 |
| [T1078](https://attack.mitre.org/techniques/T1078) | 279 |
| [T1059.004](https://attack.mitre.org/techniques/T1059/004) | 117 |
| [T1021.004](https://attack.mitre.org/techniques/T1021/004) | 3 |
| [T1105](https://attack.mitre.org/techniques/T1105) | 3 |

---

## 🔕 False Positive Summary (37 filtered)

| Reason | Count |
|---|---|
| AbuseIPDB score 0 below threshold 25 | 17 |
| AbuseIPDB score 12 below threshold 25 | 1 |
| AbuseIPDB score 16 below threshold 25 | 2 |
| AbuseIPDB score 17 below threshold 25 | 1 |
| AbuseIPDB score 19 below threshold 25 | 2 |
| AbuseIPDB score 3 below threshold 25 | 2 |
| Mass-scanner pattern: no commands, no downloads, ≤2 login attempts | 12 |

> FP threshold: AbuseIPDB score < 25. Known scanner ISPs auto-filtered.

---

## ⚙️ Pipeline Health

| Tool | Role | Status |
|---|---|---|
| Tool 05  | Network Monitor (port 2222) | ✅ HEALTHY |
| Tool 26  | Incident Timeline Generator | ✅ 418 cases |
| Tool 34  | Credential Extractor        | ✅ 1925 attempts |
| Tool 35  | SSH Fingerprint Aggregator  | ✅ 29 fingerprints |
| Tool 36  | Command Clustering          | ✅ 135 clusters |
| Tool 27  | Threat Intel Feeder         | ✅ 233 IPs enriched |
| Tool 29  | False Positive Tracker      | ✅ 37 filtered (8.8%) |
| Tool 30  | Metric Exporter             | ✅ stats.json written |
| Tool 30b | ASN Clustering              | ✅ 88 ASNs |
| Tool 31  | Malware Analyzer            | ✅ 49 files |
| Tool 33  | YARA Classifier             | ✅ 39 classified |
| Tool 28  | SOC Handover Report         | ✅ This report (v2.2) |

> **Report grouping:** 273 priority case(s) shown individually · 102 recon entry/entries in table (3 group(s) consolidating 9 session(s)).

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
_Report time: 2026-12-23T18:25:55Z_
