# 🛡 THIR · SOC Shift Handover Report

| Field | Value |
|---|---|
| **Report Date** | 2026-12-28 |
| **Generated At** | 2026-12-28T03:47:39Z |
| **Shift Time** | 03:47 UTC |
| **Honeypot Status** | ✅ HEALTHY |
| **Source** | Cowrie SSH Honeypot · Oracle Cloud HA · Port 2222 |

---

## 📊 Executive Summary

| Metric | Value |
|---|---|
| Total Sessions Captured | **112** |
| Confirmed Threats | **86** |
| False Positives Filtered | **26** (23.2%) |
| Unique Attacker IPs | **95** |
| Countries of Origin | **30** |
| High Severity Cases | **70** |
| Medium Severity Cases | **0** |
| Low Severity Cases | **42** |
| Malware Samples Analyzed | **9** HIGH · **26** MED · 0 empty upload attempt(s) |

---

## 🔑 Credential Intelligence

| Metric | Value |
|---|---|
| Total Auth Attempts | **1528** |
| Unique Credential Pairs | **1461** |
| Unique Usernames | **457** |
| Unique Passwords | **1008** |
| Successful Auth Pairs | **1510** |

**Top Usernames:**

| Username | Attempts |
|---|---|
| `root` | 559 |
| `ubuntu` | 55 |
| `admin` | 52 |
| `user` | 33 |
| `deploy` | 23 |

**Top Passwords:**

| Password | Attempts |
|---|---|
| `123456` | 84 |
| `123` | 44 |
| `1234` | 32 |
| `1` | 23 |
| `root` | 22 |

**Top Credential Pairs:**

| Username | Password | Attempts |
|---|---|---|
| `root` | `root` | 5 |
| `root` | `admin` | 4 |
| `root` | `123456` | 4 |
| `test` | `test` | 4 |
| `admin` | `vivo12345` | 4 |

**⚠️ Successful Auth Pairs (Priority — cross-reference with IR cases):**

| Username | Password | Source IP | Timestamp |
|---|---|---|---|
| `root` | `internet123` | `211.223.96.54` | 2026-12-28T00:01:13 |
| `root` | `C18FIy9BdTsZ` | `211.223.96.54` | 2026-12-28T00:01:14 |
| `root` | `admin` | `10.0.0.73` | 2026-12-28T00:01:29 |
| `root` | `Hs123456` | `10.0.0.73` | 2026-12-28T00:01:45 |
| `root` | `H0isq0Ty0TzU` | `10.0.0.73` | 2026-12-28T00:01:46 |
| `mary` | `mary123` | `2.57.122.164` | 2026-12-28T00:01:57 |
| `jennifer` | `jennifer` | `2.57.122.164` | 2026-12-28T00:04:18 |
| `alf` | `alf` | `49.207.40.162` | 2026-12-28T00:04:51 |
| `alf` | `s00cwZx0lEj0` | `49.207.40.162` | 2026-12-28T00:04:53 |
| `jennifer` | `123456` | `2.57.122.164` | 2026-12-28T00:06:31 |
| `root` | `admin` | `58.82.199.87` | 2026-12-28T00:06:53 |
| `linda` | `linda` | `2.57.122.164` | 2026-12-28T00:08:47 |
| `elizabeth` | `elizabeth` | `2.57.122.164` | 2026-12-28T00:11:04 |
| `root` | `Pj123456@` | `58.71.215.245` | 2026-12-28T00:11:55 |
| `root` | `aAtdohcnmN9T` | `58.71.215.245` | 2026-12-28T00:11:57 |
| `root` | `Pass2025!` | `10.0.0.73` | 2026-12-28T00:12:57 |
| `root` | `zcv9DJytHmkr` | `10.0.0.73` | 2026-12-28T00:12:57 |
| `root` | `q1w2e3r4` | `77.239.124.148` | 2026-12-28T00:13:18 |
| `elizabeth` | `123456` | `2.57.122.164` | 2026-12-28T00:13:22 |
| `frappe` | `frappe123` | `77.239.124.148` | 2026-12-28T00:13:24 |
_… 1490 more successful pair(s) in credentials.json_

---

## 🖥 SSH Fingerprint Intelligence

| Metric | Value |
|---|---|
| Total Sessions Parsed | **112** |
| Sessions with Fingerprint | **11** |
| Unique HASSH Fingerprints | **11** |

**Client Family Distribution:**

| Client Family | Sessions |
|---|---|
| OpenSSH | 57 |
| Go SSH scanner | 13 |
| Unknown | 1 |
| PuTTY | 1 |

**⚠️ Botnet/Scanner KEX Signatures Detected:**

| HASSH | Signature | Sessions | IPs |
|---|---|---|---|
| `f02b0c462905...` | libssh-based | 40 | 40 |
| `f10d721e02a0...` | Modern SSH client | 14 | 14 |
| `16443846184e...` | Generic scanner | 7 | 5 |
| `0a07365cc01f...` | Generic scanner | 2 | 1 |
| `7d01d047ace6...` | Mirai/variant | 2 | 2 |

**Top Fingerprints:**

| HASSH | Client | Sessions | IPs | Botnet Sig |
|---|---|---|---|---|
| `f02b0c462905...` | OpenSSH | 40 | 40 | libssh-based |
| `f10d721e02a0...` | OpenSSH | 14 | 14 | Modern SSH client |
| `16443846184e...` | Go SSH scanner | 7 | 5 | Generic scanner |
| `0a07365cc01f...` | Go SSH scanner | 2 | 1 | Generic scanner |
| `7d01d047ace6...` | Go SSH scanner | 2 | 2 | Mirai/variant |
| `95420f9d932d...` | OpenSSH | 2 | 2 | — |
| `084386fa7ae5...` | Go SSH scanner | 1 | 1 | Mirai/variant |
| `dd9bcf093c35...` | Unknown | 1 | 1 | Mirai/variant |

---

## ⚔️ Attack Campaign Intelligence

| Metric | Value |
|---|---|
| Total Command Clusters | **9** |
| Campaign Clusters | **1** |
| Highest Severity | **HIGH** |

**Active Campaigns:**

| Campaign | Severity | Sessions | IPs | TTPs |
|---|---|---|---|---|
| **Mirai/IoT Botnet** | 🔴 HIGH | 2 | 2 | `T1082, T1105, T1059.004` |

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
Source IPs: `80.94.92.69`, `92.118.39.14`

---

## 🌐 ASN Cluster Intelligence

| Metric | Value |
|---|---|
| Total IPs Analysed | **95** |
| Unique ASNs | **53** |
| High-Risk ASNs | **32** |
| Anon Infrastructure ASNs | **0** |

**Top Attack ASNs:**

| ASN | Provider | IPs | Risk |
|---|---|---|---|
| `AS0` |  | 18 | HIGH |
| `AS45102` | Alibaba (US) Technology Co., Ltd. | 12 | HIGH |
| `AS14061` | DigitalOcean, LLC | 9 | HIGH |
| `AS396982` | Google LLC | 3 | LOW |
| `AS4766` | Korea Telecom | 2 | HIGH |
| `AS45090` | Shenzhen Tencent Computer Systems Company Limited | 2 | HIGH |
| `AS3462` | Data Communication Business Group | 2 | HIGH |
| `AS37963` | Hangzhou Alibaba Advertising Co.,Ltd. | 2 | HIGH |

---

---

## 🚨 Priority Cases — Immediate Attention (56)

> Cases with auth success, command execution, or file downloads.
> Each requires individual review. Never grouped.

### 🔴 HIGH · IR-2e3d53af543f

| Field | Detail |
|---|---|
| **Source IP** | `211.223.96[.]54` |
| **First Seen** | 2026-12-28 00:01 |
| **Last Seen** | 2026-12-28 00:01 |
| **Session Duration** | 2s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-28 00:01:12` | `cowrie.session.connect` |
| `2026-12-28 00:01:12` | `cowrie.client.version` |
| `2026-12-28 00:01:12` | `cowrie.client.kex` |
| `2026-12-28 00:01:13` | `cowrie.login.success` |
| `2026-12-28 00:01:15` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `211.223.96[.]54` to AbuseIPDB if not already reported
- [ ] Block `211.223.96[.]54` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-02cc70702651

| Field | Detail |
|---|---|
| **Source IP** | `2.57.122[.]164` |
| **First Seen** | 2026-12-28 00:01 |
| **Last Seen** | 2026-12-28 00:01 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `/bin/./uname -s -v -n -r -m` |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-28 00:01:57` | `cowrie.session.connect` |
| `2026-12-28 00:01:57` | `cowrie.client.version` |
| `2026-12-28 00:01:57` | `cowrie.client.kex` |
| `2026-12-28 00:01:57` | `cowrie.login.success` |
| `2026-12-28 00:01:58` | `cowrie.session.params` |
| `2026-12-28 00:01:58` | `cowrie.command.input` |
| `2026-12-28 00:01:58` | `cowrie.log.closed` |
| `2026-12-28 00:01:58` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `2.57.122[.]164` to AbuseIPDB if not already reported
- [ ] Block `2.57.122[.]164` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-6bceba597eed

| Field | Detail |
|---|---|
| **Source IP** | `49.207.40[.]162` |
| **First Seen** | 2026-12-28 00:04 |
| **Last Seen** | 2026-12-28 00:04 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-28 00:04:49` | `cowrie.session.connect` |
| `2026-12-28 00:04:49` | `cowrie.client.version` |
| `2026-12-28 00:04:50` | `cowrie.client.kex` |
| `2026-12-28 00:04:51` | `cowrie.login.success` |
| `2026-12-28 00:04:53` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `49.207.40[.]162` to AbuseIPDB if not already reported
- [ ] Block `49.207.40[.]162` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-160199acf96a

| Field | Detail |
|---|---|
| **Source IP** | `58.71.215[.]245` |
| **First Seen** | 2026-12-28 00:11 |
| **Last Seen** | 2026-12-28 00:11 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-28 00:11:53` | `cowrie.session.connect` |
| `2026-12-28 00:11:53` | `cowrie.client.version` |
| `2026-12-28 00:11:54` | `cowrie.client.kex` |
| `2026-12-28 00:11:55` | `cowrie.login.success` |
| `2026-12-28 00:11:57` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `58.71.215[.]245` to AbuseIPDB if not already reported
- [ ] Block `58.71.215[.]245` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-ddbbb34c3d32

| Field | Detail |
|---|---|
| **Source IP** | `77.239.124[.]148` |
| **First Seen** | 2026-12-28 00:13 |
| **Last Seen** | 2026-12-28 00:13 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `uname -s -v -n -r -m` |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-28 00:13:18` | `cowrie.session.connect` |
| `2026-12-28 00:13:18` | `cowrie.client.version` |
| `2026-12-28 00:13:18` | `cowrie.client.kex` |
| `2026-12-28 00:13:18` | `cowrie.login.success` |
| `2026-12-28 00:13:19` | `cowrie.session.params` |
| `2026-12-28 00:13:19` | `cowrie.command.input` |
| `2026-12-28 00:13:19` | `cowrie.log.closed` |
| `2026-12-28 00:13:19` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `77.239.124[.]148` to AbuseIPDB if not already reported
- [ ] Block `77.239.124[.]148` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-f97a58428773

| Field | Detail |
|---|---|
| **Source IP** | `85.137.165[.]197` |
| **First Seen** | 2026-12-28 00:16 |
| **Last Seen** | 2026-12-28 00:16 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-28 00:16:53` | `cowrie.session.connect` |
| `2026-12-28 00:16:53` | `cowrie.client.version` |
| `2026-12-28 00:16:53` | `cowrie.client.kex` |
| `2026-12-28 00:16:53` | `cowrie.login.success` |
| `2026-12-28 00:16:54` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `85.137.165[.]197` to AbuseIPDB if not already reported
- [ ] Block `85.137.165[.]197` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-8d1dfd69e71a

| Field | Detail |
|---|---|
| **Source IP** | `47.84.25[.]197` |
| **First Seen** | 2026-12-28 00:28 |
| **Last Seen** | 2026-12-28 00:28 |
| **Session Duration** | 4s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-28 00:28:05` | `cowrie.session.connect` |
| `2026-12-28 00:28:05` | `cowrie.client.version` |
| `2026-12-28 00:28:05` | `cowrie.client.kex` |
| `2026-12-28 00:28:07` | `cowrie.login.success` |
| `2026-12-28 00:28:09` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `47.84.25[.]197` to AbuseIPDB if not already reported
- [ ] Block `47.84.25[.]197` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-30a820e01a26

| Field | Detail |
|---|---|
| **Source IP** | `194.31.141[.]6` |
| **First Seen** | 2026-12-28 00:28 |
| **Last Seen** | 2026-12-28 00:31 |
| **Session Duration** | 180s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-28 00:28:08` | `cowrie.session.connect` |
| `2026-12-28 00:28:08` | `cowrie.login.success` |
| `2026-12-28 00:28:08` | `cowrie.session.params` |
| `2026-12-28 00:31:08` | `cowrie.log.closed` |
| `2026-12-28 00:31:08` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `194.31.141[.]6` to AbuseIPDB if not already reported
- [ ] Block `194.31.141[.]6` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-8fa957fc4cf7

| Field | Detail |
|---|---|
| **Source IP** | `45.154.89[.]168` |
| **First Seen** | 2026-12-28 00:29 |
| **Last Seen** | 2026-12-28 00:29 |
| **Session Duration** | 2s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-28 00:29:28` | `cowrie.session.connect` |
| `2026-12-28 00:29:28` | `cowrie.client.version` |
| `2026-12-28 00:29:29` | `cowrie.client.kex` |
| `2026-12-28 00:29:29` | `cowrie.login.success` |
| `2026-12-28 00:29:31` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `45.154.89[.]168` to AbuseIPDB if not already reported
- [ ] Block `45.154.89[.]168` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-6f896473df8d

| Field | Detail |
|---|---|
| **Source IP** | `8.222.164[.]31` |
| **First Seen** | 2026-12-28 00:30 |
| **Last Seen** | 2026-12-28 00:30 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-28 00:30:54` | `cowrie.session.connect` |
| `2026-12-28 00:30:54` | `cowrie.client.version` |
| `2026-12-28 00:30:54` | `cowrie.client.kex` |
| `2026-12-28 00:30:56` | `cowrie.login.success` |
| `2026-12-28 00:30:57` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `8.222.164[.]31` to AbuseIPDB if not already reported
- [ ] Block `8.222.164[.]31` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-64a722c77c6c

| Field | Detail |
|---|---|
| **Source IP** | `64.226.95[.]163` |
| **First Seen** | 2026-12-28 00:36 |
| **Last Seen** | 2026-12-28 00:36 |
| **Session Duration** | 11s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-28 00:36:15` | `cowrie.session.connect` |
| `2026-12-28 00:36:21` | `cowrie.login.success` |
| `2026-12-28 00:36:22` | `cowrie.session.params` |
| `2026-12-28 00:36:26` | `cowrie.log.closed` |
| `2026-12-28 00:36:26` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `64.226.95[.]163` to AbuseIPDB if not already reported
- [ ] Block `64.226.95[.]163` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-84aea2a35858

| Field | Detail |
|---|---|
| **Source IP** | `64.226.95[.]163` |
| **First Seen** | 2026-12-28 00:37 |
| **Last Seen** | 2026-12-28 00:37 |
| **Session Duration** | 7s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `From: <sip:nm@nm>;tag=root, To: <sip:nm2@nm2>, Call-ID: 50000, CSeq: 42 OPTIONS, Max-Forwards: 70` |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-28 00:37:20` | `cowrie.session.connect` |
| `2026-12-28 00:37:20` | `cowrie.login.success` |
| `2026-12-28 00:37:21` | `cowrie.session.params` |
| `2026-12-28 00:37:21` | `cowrie.command.input` |
| `2026-12-28 00:37:21` | `cowrie.command.failed` |
| `2026-12-28 00:37:21` | `cowrie.command.input` |
| `2026-12-28 00:37:21` | `cowrie.command.failed` |
| `2026-12-28 00:37:21` | `cowrie.command.input` |
| `2026-12-28 00:37:21` | `cowrie.command.failed` |
| `2026-12-28 00:37:21` | `cowrie.command.input` |
| `2026-12-28 00:37:21` | `cowrie.command.failed` |
| `2026-12-28 00:37:21` | `cowrie.command.input` |
| `2026-12-28 00:37:21` | `cowrie.command.failed` |
| `2026-12-28 00:37:21` | `cowrie.command.input` |
| `2026-12-28 00:37:21` | `cowrie.command.failed` |
| … | _7 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `64.226.95[.]163` to AbuseIPDB if not already reported
- [ ] Block `64.226.95[.]163` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-2053a0bf25d8

| Field | Detail |
|---|---|
| **Source IP** | `159.223.17[.]150` |
| **First Seen** | 2026-12-28 00:37 |
| **Last Seen** | 2026-12-28 00:37 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `User-Agent: Mozilla/5.0 (compatible; Odin; hxxps://docs.getodin.com/), Accept: */*, Accept-Encoding: gzip` |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-28 00:37:28` | `cowrie.session.connect` |
| `2026-12-28 00:37:28` | `cowrie.login.success` |
| `2026-12-28 00:37:29` | `cowrie.session.params` |
| `2026-12-28 00:37:29` | `cowrie.command.input` |
| `2026-12-28 00:37:29` | `cowrie.command.input` |
| `2026-12-28 00:37:29` | `cowrie.command.failed` |
| `2026-12-28 00:37:29` | `cowrie.command.input` |
| `2026-12-28 00:37:29` | `cowrie.command.failed` |
| `2026-12-28 00:37:29` | `cowrie.command.input` |
| `2026-12-28 00:37:29` | `cowrie.log.closed` |
| `2026-12-28 00:37:29` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `159.223.17[.]150` to AbuseIPDB if not already reported
- [ ] Block `159.223.17[.]150` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-82dc791eee50

| Field | Detail |
|---|---|
| **Source IP** | `142.93.166[.]207` |
| **First Seen** | 2026-12-28 00:37 |
| **Last Seen** | 2026-12-28 00:37 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `User-Agent: Go-http-client/1.1, Connection: close` |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-28 00:37:29` | `cowrie.session.connect` |
| `2026-12-28 00:37:29` | `cowrie.login.success` |
| `2026-12-28 00:37:29` | `cowrie.session.params` |
| `2026-12-28 00:37:29` | `cowrie.command.input` |
| `2026-12-28 00:37:29` | `cowrie.command.failed` |
| `2026-12-28 00:37:29` | `cowrie.command.input` |
| `2026-12-28 00:37:29` | `cowrie.command.failed` |
| `2026-12-28 00:37:29` | `cowrie.command.input` |
| `2026-12-28 00:37:29` | `cowrie.log.closed` |
| `2026-12-28 00:37:29` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `142.93.166[.]207` to AbuseIPDB if not already reported
- [ ] Block `142.93.166[.]207` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-28abe096d963

| Field | Detail |
|---|---|
| **Source IP** | `8.136.16[.]55` |
| **First Seen** | 2026-12-28 00:37 |
| **Last Seen** | 2026-12-28 00:37 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-28 00:37:34` | `cowrie.session.connect` |
| `2026-12-28 00:37:34` | `cowrie.client.version` |
| `2026-12-28 00:37:34` | `cowrie.client.kex` |
| `2026-12-28 00:37:36` | `cowrie.login.success` |
| `2026-12-28 00:37:38` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `8.136.16[.]55` to AbuseIPDB if not already reported
- [ ] Block `8.136.16[.]55` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-8388a3274974

| Field | Detail |
|---|---|
| **Source IP** | `77.90.185[.]29` |
| **First Seen** | 2026-12-28 00:40 |
| **Last Seen** | 2026-12-28 00:40 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-28 00:40:16` | `cowrie.session.connect` |
| `2026-12-28 00:40:16` | `cowrie.client.version` |
| `2026-12-28 00:40:16` | `cowrie.client.kex` |
| `2026-12-28 00:40:17` | `cowrie.login.success` |
| `2026-12-28 00:40:17` | `cowrie.direct-tcpip.request` |
| `2026-12-28 00:40:17` | `cowrie.direct-tcpip.ja4` |
| `2026-12-28 00:40:17` | `cowrie.direct-tcpip.data` |
| `2026-12-28 00:40:17` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `77.90.185[.]29` to AbuseIPDB if not already reported
- [ ] Block `77.90.185[.]29` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-25b845e6e3db

| Field | Detail |
|---|---|
| **Source IP** | `43.153.35[.]126` |
| **First Seen** | 2026-12-28 00:44 |
| **Last Seen** | 2026-12-28 00:44 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-28 00:44:12` | `cowrie.session.connect` |
| `2026-12-28 00:44:12` | `cowrie.client.version` |
| `2026-12-28 00:44:12` | `cowrie.client.kex` |
| `2026-12-28 00:44:12` | `cowrie.login.success` |
| `2026-12-28 00:44:13` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `43.153.35[.]126` to AbuseIPDB if not already reported
- [ ] Block `43.153.35[.]126` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-1a180291f71c

| Field | Detail |
|---|---|
| **Source IP** | `138.226.239[.]234` |
| **First Seen** | 2026-12-28 00:45 |
| **Last Seen** | 2026-12-28 00:45 |
| **Session Duration** | 2s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-28 00:45:24` | `cowrie.session.connect` |
| `2026-12-28 00:45:24` | `cowrie.client.version` |
| `2026-12-28 00:45:24` | `cowrie.client.kex` |
| `2026-12-28 00:45:25` | `cowrie.login.success` |
| `2026-12-28 00:45:26` | `cowrie.direct-tcpip.request` |
| `2026-12-28 00:45:26` | `cowrie.direct-tcpip.ja4` |
| `2026-12-28 00:45:26` | `cowrie.direct-tcpip.data` |
| `2026-12-28 00:45:26` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `138.226.239[.]234` to AbuseIPDB if not already reported
- [ ] Block `138.226.239[.]234` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-4de3beef37eb

| Field | Detail |
|---|---|
| **Source IP** | `143.198.66[.]0` |
| **First Seen** | 2026-12-28 00:45 |
| **Last Seen** | 2026-12-28 00:45 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-28 00:45:42` | `cowrie.session.connect` |
| `2026-12-28 00:45:42` | `cowrie.client.version` |
| `2026-12-28 00:45:42` | `cowrie.client.kex` |
| `2026-12-28 00:45:43` | `cowrie.login.success` |
| `2026-12-28 00:45:43` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `143.198.66[.]0` to AbuseIPDB if not already reported
- [ ] Block `143.198.66[.]0` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-7c155126a84f

| Field | Detail |
|---|---|
| **Source IP** | `47.239.251[.]49` |
| **First Seen** | 2026-12-28 00:45 |
| **Last Seen** | 2026-12-28 00:46 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-28 00:45:58` | `cowrie.session.connect` |
| `2026-12-28 00:45:58` | `cowrie.client.version` |
| `2026-12-28 00:45:58` | `cowrie.client.kex` |
| `2026-12-28 00:45:59` | `cowrie.login.success` |
| `2026-12-28 00:46:01` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `47.239.251[.]49` to AbuseIPDB if not already reported
- [ ] Block `47.239.251[.]49` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-560a7c33f585

| Field | Detail |
|---|---|
| **Source IP** | `182.44.18[.]138` |
| **First Seen** | 2026-12-28 00:50 |
| **Last Seen** | 2026-12-28 00:50 |
| **Session Duration** | 25s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-28 00:50:07` | `cowrie.session.connect` |
| `2026-12-28 00:50:07` | `cowrie.client.version` |
| `2026-12-28 00:50:08` | `cowrie.client.kex` |
| `2026-12-28 00:50:17` | `cowrie.login.success` |
| `2026-12-28 00:50:33` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `182.44.18[.]138` to AbuseIPDB if not already reported
- [ ] Block `182.44.18[.]138` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-4ac832ddf6b1

| Field | Detail |
|---|---|
| **Source IP** | `190.19.15[.]62` |
| **First Seen** | 2026-12-28 00:55 |
| **Last Seen** | 2026-12-28 00:55 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-28 00:55:00` | `cowrie.session.connect` |
| `2026-12-28 00:55:00` | `cowrie.client.version` |
| `2026-12-28 00:55:00` | `cowrie.client.kex` |
| `2026-12-28 00:55:02` | `cowrie.login.success` |
| `2026-12-28 00:55:03` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `190.19.15[.]62` to AbuseIPDB if not already reported
- [ ] Block `190.19.15[.]62` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-a1e9899e6e7e

| Field | Detail |
|---|---|
| **Source IP** | `85.198.98[.]125` |
| **First Seen** | 2026-12-28 00:55 |
| **Last Seen** | 2026-12-28 00:55 |
| **Session Duration** | 2s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-28 00:55:39` | `cowrie.session.connect` |
| `2026-12-28 00:55:39` | `cowrie.client.version` |
| `2026-12-28 00:55:39` | `cowrie.client.kex` |
| `2026-12-28 00:55:39` | `cowrie.login.success` |
| `2026-12-28 00:55:41` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `85.198.98[.]125` to AbuseIPDB if not already reported
- [ ] Block `85.198.98[.]125` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-26152938c0d0

| Field | Detail |
|---|---|
| **Source IP** | `42.193.124[.]173` |
| **First Seen** | 2026-12-28 00:58 |
| **Last Seen** | 2026-12-28 00:58 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-28 00:58:49` | `cowrie.session.connect` |
| `2026-12-28 00:58:49` | `cowrie.client.version` |
| `2026-12-28 00:58:49` | `cowrie.client.kex` |
| `2026-12-28 00:58:50` | `cowrie.login.success` |
| `2026-12-28 00:58:52` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `42.193.124[.]173` to AbuseIPDB if not already reported
- [ ] Block `42.193.124[.]173` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-67fd32ee5125

| Field | Detail |
|---|---|
| **Source IP** | `197.221.232[.]44` |
| **First Seen** | 2026-12-28 01:05 |
| **Last Seen** | 2026-12-28 01:05 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-28 01:05:04` | `cowrie.session.connect` |
| `2026-12-28 01:05:04` | `cowrie.client.version` |
| `2026-12-28 01:05:04` | `cowrie.client.kex` |
| `2026-12-28 01:05:06` | `cowrie.login.success` |
| `2026-12-28 01:05:08` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `197.221.232[.]44` to AbuseIPDB if not already reported
- [ ] Block `197.221.232[.]44` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### Additional priority cases (31) — compact view

| Case | Severity | Source IP | First Seen | Auth | Cmds | DL | TTPs |
|---|---|---|---|---|---|---|---|
| IR-d7551a3dffce | HIGH | `5.135.179[.]178` | 2026-12-28 01:09 | Y | 0 | 0 | `T1078 · T1592` |
| IR-3185701a9a21 | HIGH | `123.58.210[.]206` | 2026-12-28 01:16 | Y | 1 | 0 | `T1078` |
| IR-8825004b965f | HIGH | `159.65.5[.]246` | 2026-12-28 01:22 | Y | 0 | 0 | `T1078 · T1592` |
| IR-5238b9e7e9ec | HIGH | `47.85.165[.]151` | 2026-12-28 01:22 | Y | 0 | 0 | `T1078 · T1592` |
| IR-a268f82d5132 | HIGH | `80.94.92[.]69` | 2026-12-28 01:28 | Y | 0 | 0 | `T1078` |
| IR-c4cb0e959878 | HIGH | `80.94.92[.]69` | 2026-12-28 01:28 | Y | 4 | 0 | `T1078 · T1083` |
| IR-c3a18ca60e0e | HIGH | `8.219.186[.]121` | 2026-12-28 01:33 | Y | 0 | 0 | `T1078 · T1592` |
| IR-6a01b6d06d06 | HIGH | `47.254.159[.]97` | 2026-12-28 01:38 | Y | 2 | 0 | `T1078 · T1105` |
| IR-6c8f383f1147 | HIGH | `159.203.161[.]10` | 2026-12-28 01:40 | Y | 0 | 0 | `T1078 · T1592` |
| IR-7abbab504114 | HIGH | `129.121.143[.]33` | 2026-12-28 01:43 | Y | 0 | 0 | `T1078 · T1592` |
| IR-b44b5503b214 | HIGH | `205.237.152[.]164` | 2026-12-28 01:47 | Y | 0 | 0 | `T1078 · T1592` |
| IR-68c887d73dd4 | HIGH | `92.118.39[.]14` | 2026-12-28 01:48 | Y | 4 | 0 | `T1078 · T1083` |
| IR-43f821316f1a | HIGH | `8.217.222[.]86` | 2026-12-28 01:48 | Y | 0 | 0 | `T1078 · T1592` |
| IR-75ac9029210f | HIGH | `172.56.107[.]22` | 2026-12-28 01:48 | Y | 0 | 0 | `T1078 · T1592` |
| IR-fbc12dd1b994 | HIGH | `124.221.231[.]55` | 2026-12-28 01:55 | Y | 0 | 0 | `T1078 · T1592` |
| IR-ec3b40d923a9 | HIGH | `47.236.206[.]240` | 2026-12-28 01:59 | Y | 0 | 0 | `T1078 · T1592` |
| IR-16fbc5746537 | HIGH | `77.239.124[.]148` | 2026-12-28 02:00 | Y | 1 | 0 | `T1078 · T1592` |
| IR-f7ed9b5860d6 | HIGH | `193.47.62[.]147` | 2026-12-28 02:03 | Y | 1 | 0 | `T1078 · T1592` |
| IR-f36c59c55d5a | HIGH | `91.126.95[.]174` | 2026-12-28 02:04 | Y | 0 | 0 | `T1078 · T1592` |
| IR-3b8be4341f74 | HIGH | `114.34.57[.]52` | 2026-12-28 02:05 | Y | 0 | 0 | `T1078 · T1592` |
| IR-5c6b64c5aea7 | HIGH | `8.222.166[.]144` | 2026-12-28 02:09 | Y | 0 | 0 | `T1078 · T1592` |
| IR-8c4a03052388 | HIGH | `47.236.100[.]114` | 2026-12-28 02:11 | Y | 0 | 0 | `T1078 · T1592` |
| IR-d231be06aca2 | HIGH | `47.89.231[.]45` | 2026-12-28 02:11 | Y | 0 | 0 | `T1078 · T1592` |
| IR-774d5de6a2cd | HIGH | `47.91.88[.]11` | 2026-12-28 02:21 | Y | 0 | 0 | `T1078 · T1592` |
| IR-9077fc3a195d | HIGH | `47.237.23[.]192` | 2026-12-28 02:23 | Y | 0 | 0 | `T1078 · T1592` |
| IR-eefe8ae3d39f | HIGH | `206.189.75[.]41` | 2026-12-28 02:23 | Y | 0 | 0 | `T1078 · T1592` |
| IR-0c0d3de8133c | HIGH | `47.116.132[.]150` | 2026-12-28 02:31 | Y | 0 | 0 | `T1078 · T1592` |
| IR-a1b92a613581 | HIGH | `8.222.160[.]238` | 2026-12-28 02:32 | Y | 0 | 0 | `T1078 · T1592` |
| IR-66aac4990357 | HIGH | `49.51.241[.]64` | 2026-12-28 02:35 | Y | 0 | 0 | `T1078 · T1592` |
| IR-206e84211dab | HIGH | `5.199.143[.]79` | 2026-12-28 02:41 | Y | 0 | 0 | `T1078 · T1592` |
| IR-e93d733a4b9e | HIGH | `47.236.84[.]199` | 2026-12-28 02:50 | Y | 0 | 0 | `T1078 · T1592` |

---

## 📡 Reconnaissance Activity — Grouped by Source IP

> Repeated connect/close sessions with no auth success, commands, or downloads.
> Grouped within a 120-minute window per IP to reduce noise.

| IP | Sessions | First Seen | Last Seen | Duration | Login Attempts | TTPs | Severity |
|---|---|---|---|---|---|---|---|
| `186.195.16[.]41` | **2** | 2026-12-28 01:40 | 2026-12-28 02:49 | 1m | 0 | `T1592` | 🟢 LOW |
| `193.47.62[.]147` | **2** | 2026-12-28 01:58 | 2026-12-28 02:25 | 0m | 1 | `T1110.001 · T1592` | 🟢 LOW |
| `101.200.243[.]197` | 1 | 2026-12-28 02:51 | 2026-12-28 02:51 | 1s | 0 | `T1592` | 🟢 LOW |
| `109.194.108[.]73` | 1 | 2026-12-28 01:54 | 2026-12-28 01:54 | 1s | 0 | `T1592` | 🟢 LOW |
| `115.191.40[.]49` | 1 | 2026-12-28 02:16 | 2026-12-28 02:18 | 120s | 0 | `T1592` | 🟢 LOW |
| `123.58.210[.]206` | 1 | 2026-12-28 01:16 | 2026-12-28 01:16 | 7s | 0 | `T1592` | 🟢 LOW |
| `14.103.118[.]107` | 1 | 2026-12-28 00:10 | 2026-12-28 00:12 | 120s | 0 | `T1592` | 🟢 LOW |
| `142.93.166[.]207` | 1 | 2026-12-28 00:37 | 2026-12-28 00:37 | 0s | 0 | `T1592` | 🟢 LOW |
| `144.31.25[.]8` | 1 | 2026-12-28 00:10 | 2026-12-28 00:10 | 5s | 0 | `T1592` | 🟢 LOW |
| `159.223.17[.]150` | 1 | 2026-12-28 00:37 | 2026-12-28 00:37 | 0s | 0 | `T1592` | 🟢 LOW |
| `164.92.228[.]212` | 1 | 2026-12-28 00:37 | 2026-12-28 00:37 | 20s | 0 | `T1592` | 🟢 LOW |
| `170.64.130[.]197` | 1 | 2026-12-28 00:53 | 2026-12-28 00:53 | 0s | 0 | `T1592` | 🟢 LOW |
| `182.44.18[.]138` | 1 | 2026-12-28 00:50 | 2026-12-28 00:52 | 120s | 0 | `T1592` | 🟢 LOW |
| `2.57.122[.]164` | 1 | 2026-12-28 00:18 | 2026-12-28 00:18 | 1s | 1 | `T1110.001 · T1592` | 🟢 LOW |
| `31.129.240[.]132` | 1 | 2026-12-28 02:31 | 2026-12-28 02:31 | 13s | 0 | `T1592` | 🟢 LOW |
| `47.254.159[.]97` | 1 | 2026-12-28 01:37 | 2026-12-28 01:37 | 0s | 0 | `T1592` | 🟢 LOW |
| `64.226.73[.]152` | 1 | 2026-12-28 00:37 | 2026-12-28 00:37 | 0s | 0 | `T1592` | 🟢 LOW |
| `64.226.95[.]163` | 1 | 2026-12-28 00:36 | 2026-12-28 00:36 | 0s | 0 | `T1592` | 🟢 LOW |
| `66.132.172[.]97` | 1 | 2026-12-28 01:50 | 2026-12-28 01:50 | 0s | 0 | `T1592` | 🟢 LOW |
| `66.69.101[.]172` | 1 | 2026-12-28 00:11 | 2026-12-28 00:11 | 0s | 0 | `T1592` | 🟢 LOW |
| `67.161.251[.]203` | 1 | 2026-12-28 00:52 | 2026-12-28 00:52 | 0s | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]148` | 1 | 2026-12-28 00:12 | 2026-12-28 00:12 | 8s | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]168` | 1 | 2026-12-28 01:27 | 2026-12-28 01:27 | 0s | 0 | `T1592` | 🟢 LOW |
| `77.90.185[.]14` | 1 | 2026-12-28 02:47 | 2026-12-28 02:47 | 0s | 0 | `T1592` | 🟢 LOW |
| `78.128.114[.]118` | 1 | 2026-12-28 02:41 | 2026-12-28 02:41 | 0s | 0 | `T1592` | 🟢 LOW |
| `80.94.92[.]69` | 1 | 2026-12-28 01:28 | 2026-12-28 01:28 | 0s | 0 | `T1592` | 🟢 LOW |
| `86.237.103[.]180` | 1 | 2026-12-28 02:44 | 2026-12-28 02:44 | 0s | 0 | `T1592` | 🟢 LOW |
| `92.118.39[.]14` | 1 | 2026-12-28 01:48 | 2026-12-28 01:48 | 0s | 0 | `T1592` | 🟢 LOW |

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
| `92.118.39[.]14` | RO | DMZHOST | **100** ⚠️ | 50 |
| `47.237.23[.]192` | SG | Alibaba Cloud LLC | **100** ⚠️ | 7 |
| `77.239.124[.]168` | NL | ROCKET & MARINICA LTD | **100** ⚠️ | 50 |
| `47.84.25[.]197` | SG | Alibaba Cloud LLC | **100** ⚠️ | 7 |
| `205.237.152[.]164` | US | KanOkla Communications, LLC | **100** ⚠️ | 6 |
| `85.198.98[.]125` | RU | Beget LLC | **100** ⚠️ | 3 |
| `193.47.62[.]147` | NL | BESTDC LIMITED | **100** ⚠️ | 50 |
| `64.226.95[.]163` | DE | DigitalOcean, LLC | **100** ⚠️ | 2 |
| `78.128.114[.]118` | BG | Tamatiya EOOD | **100** ⚠️ | 50 |
| `8.222.160[.]238` | SG | Alibaba Cloud (Singapore) Private Limited | **100** ⚠️ | 7 |

---

## 🎯 Top TTPs Observed (MITRE ATT&CK)

| TTP ID | Count |
|---|---|
| [T1592](https://attack.mitre.org/techniques/T1592) | 72 |
| [T1078](https://attack.mitre.org/techniques/T1078) | 70 |
| [T1083](https://attack.mitre.org/techniques/T1083) | 3 |
| [T1110.001](https://attack.mitre.org/techniques/T1110/001) | 3 |
| [T1105](https://attack.mitre.org/techniques/T1105) | 1 |

---

## 🔕 False Positive Summary (26 filtered)

| Reason | Count |
|---|---|
| AbuseIPDB score 0 below threshold 25 | 11 |
| AbuseIPDB score 13 below threshold 25 | 1 |
| AbuseIPDB score 15 below threshold 25 | 1 |
| AbuseIPDB score 17 below threshold 25 | 1 |
| AbuseIPDB score 2 below threshold 25 | 4 |
| AbuseIPDB score 21 below threshold 25 | 1 |
| AbuseIPDB score 23 below threshold 25 | 2 |
| AbuseIPDB score 5 below threshold 25 | 1 |
| Mass-scanner pattern: no commands, no downloads, ≤2 login attempts | 4 |

> FP threshold: AbuseIPDB score < 25. Known scanner ISPs auto-filtered.

---

## ⚙️ Pipeline Health

| Tool | Role | Status |
|---|---|---|
| Tool 05  | Network Monitor (port 2222) | ✅ HEALTHY |
| Tool 26  | Incident Timeline Generator | ✅ 112 cases |
| Tool 34  | Credential Extractor        | ✅ 1528 attempts |
| Tool 35  | SSH Fingerprint Aggregator  | ✅ 11 fingerprints |
| Tool 36  | Command Clustering          | ✅ 9 clusters |
| Tool 27  | Threat Intel Feeder         | ✅ 95 IPs enriched |
| Tool 29  | False Positive Tracker      | ✅ 26 filtered (23.2%) |
| Tool 30  | Metric Exporter             | ✅ stats.json written |
| Tool 30b | ASN Clustering              | ✅ 53 ASNs |
| Tool 31  | Malware Analyzer            | ✅ 49 files |
| Tool 33  | YARA Classifier             | ✅ 39 classified |
| Tool 28  | SOC Handover Report         | ✅ This report (v2.2) |

> **Report grouping:** 56 priority case(s) shown individually · 28 recon entry/entries in table (2 group(s) consolidating 4 session(s)).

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
_Report time: 2026-12-28T03:47:39Z_
