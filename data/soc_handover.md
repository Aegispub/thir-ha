# 🛡 THIR · SOC Shift Handover Report

| Field | Value |
|---|---|
| **Report Date** | 2026-12-15 |
| **Generated At** | 2026-12-15T09:11:06Z |
| **Shift Time** | 09:11 UTC |
| **Honeypot Status** | ✅ HEALTHY |
| **Source** | Cowrie SSH Honeypot · Oracle Cloud HA · Port 2222 |

---

## 📊 Executive Summary

| Metric | Value |
|---|---|
| Total Sessions Captured | **200** |
| Confirmed Threats | **173** |
| False Positives Filtered | **27** (13.5%) |
| Unique Attacker IPs | **100** |
| Countries of Origin | **31** |
| High Severity Cases | **106** |
| Medium Severity Cases | **1** |
| Low Severity Cases | **93** |
| Malware Samples Analyzed | **95** HIGH · **262** MED · 367 empty upload attempt(s) |

---

## 🔑 Credential Intelligence

| Metric | Value |
|---|---|
| Total Auth Attempts | **1422** |
| Unique Credential Pairs | **1340** |
| Unique Usernames | **430** |
| Unique Passwords | **908** |
| Successful Auth Pairs | **1401** |

**Top Usernames:**

| Username | Attempts |
|---|---|
| `root` | 571 |
| `admin` | 40 |
| `ubuntu` | 39 |
| `user` | 25 |
| `deploy` | 23 |

**Top Passwords:**

| Password | Attempts |
|---|---|
| `123456` | 80 |
| `123` | 44 |
| `1234` | 33 |
| `12345678` | 22 |
| `1` | 21 |

**Top Credential Pairs:**

| Username | Password | Attempts |
|---|---|---|
| `pi` | `abcd1234` | 8 |
| `root` | `123` | 4 |
| `admin` | `admin` | 4 |
| `root` | `1234` | 4 |
| `root` | `12345` | 4 |

**⚠️ Successful Auth Pairs (Priority — cross-reference with IR cases):**

| Username | Password | Source IP | Timestamp |
|---|---|---|---|
| `ansible` | `ansible` | `193.47.62.148` | 2026-12-15T00:49:52 |
| `root` | `123` | `80.94.92.55` | 2026-12-15T00:51:41 |
| `root` | `abc@123 Password01 P@ssword 123456 12345678 qwerty 12345 123456789 ` | `5.255.99.194` | 2026-12-15T00:53:44 |
| `root` | `` | `180.93.63.2` | 2026-12-15T01:06:29 |
| `root` | `ubuntu` | `36.133.163.5` | 2026-12-15T01:07:48 |
| `root` | `1` | `10.0.0.73` | 2026-12-15T01:17:19 |
| `pi` | `blueberry` | `102.220.88.160` | 2026-12-15T01:21:20 |
| `pi` | `raspberry` | `102.220.88.160` | 2026-12-15T01:21:20 |
| `pi` | `123456` | `102.220.88.160` | 2026-12-15T01:21:20 |
| `pi` | `1111` | `102.220.88.160` | 2026-12-15T01:21:20 |
| `pi` | `121314` | `102.220.88.160` | 2026-12-15T01:21:20 |
| `pi` | `goaway` | `102.220.88.160` | 2026-12-15T01:21:20 |
| `pi` | `abcd1234` | `10.0.0.73` | 2026-12-15T01:48:44 |
| `support` | `support` | `123.51.28.218` | 2026-12-15T01:51:18 |
| `support` | `support` | `10.0.0.73` | 2026-12-15T01:52:31 |
| `root` | `xc3511` | `45.198.224.192` | 2026-12-15T01:58:12 |
| `root` | `---fuck_you----` | `206.189.63.208` | 2026-12-15T02:18:45 |
| `admin` | `admin` | `35.210.239.143` | 2026-12-15T02:31:47 |
| `root` | `1` | `195.178.110.217` | 2026-12-15T02:51:35 |
| `root` | `12` | `195.178.110.217` | 2026-12-15T02:53:04 |
_… 1381 more successful pair(s) in credentials.json_

---

## 🖥 SSH Fingerprint Intelligence

| Metric | Value |
|---|---|
| Total Sessions Parsed | **200** |
| Sessions with Fingerprint | **22** |
| Unique HASSH Fingerprints | **22** |

**Client Family Distribution:**

| Client Family | Sessions |
|---|---|
| Go SSH scanner | 107 |
| libssh | 4 |
| Unknown | 4 |
| Paramiko (Python) | 2 |
| OpenSSH | 1 |

**⚠️ Botnet/Scanner KEX Signatures Detected:**

| HASSH | Signature | Sessions | IPs |
|---|---|---|---|
| `2ec37a7cc8da...` | Mirai/variant | 71 | 4 |
| `16443846184e...` | Generic scanner | 11 | 9 |
| `0a07365cc01f...` | Generic scanner | 6 | 2 |
| `98ddc5604ef6...` | Modern SSH client | 2 | 2 |
| `be31134219a2...` | Modern SSH client | 2 | 1 |

**Top Fingerprints:**

| HASSH | Client | Sessions | IPs | Botnet Sig |
|---|---|---|---|---|
| `2ec37a7cc8da...` | Go SSH scanner | 71 | 4 | Mirai/variant |
| `16443846184e...` | Go SSH scanner | 11 | 9 | Generic scanner |
| `95420f9d932d...` | Go SSH scanner | 9 | 9 | — |
| `0a07365cc01f...` | Go SSH scanner | 6 | 2 | Generic scanner |
| `98ddc5604ef6...` | Go SSH scanner | 2 | 2 | Modern SSH client |
| `be31134219a2...` | libssh | 2 | 1 | Modern SSH client |
| `b7ecb387a4d7...` | Unknown | 2 | 2 | Generic scanner |
| `39810c8bc443...` | Go SSH scanner | 2 | 2 | Mirai/variant |

---

## ⚔️ Attack Campaign Intelligence

| Metric | Value |
|---|---|
| Total Command Clusters | **84** |
| Campaign Clusters | **2** |
| Highest Severity | **HIGH** |

**Active Campaigns:**

| Campaign | Severity | Sessions | IPs | TTPs |
|---|---|---|---|---|
| **Mirai/IoT Botnet** | 🔴 HIGH | 1 | 1 | `T1105, T1082, T1140, T1059.004` |
| **Mirai/IoT Botnet** | 🔴 HIGH | 1 | 1 | `T1082, T1592, T1105, T1059.004` |

**🔴 HIGH · Mirai/IoT Botnet**

> Mirai-family IoT botnet. Executes busybox payloads for DDoS bot recruitment.

Representative commands:
```
mkdir -p /var/.c/.s 2>/dev/null; cat > /var/.c/.s/.u
```
```
mkdir -p /var/.c/.s 2>/dev/null; dd of=/var/.c/.s/.u bs=4096 2>/dev/null
```
```
mkdir -p /var/.c/.s 2>/dev/null; busybox cat > /var/.c/.s/.u
```
```
mkdir -p /var/.c/.s 2>/dev/null; busybox dd of=/var/.c/.s/.u 2>/dev/null
```
```
scp -t '/var/.c/.s/.u'
```
Source IPs: `195.226.92.4`

**🔴 HIGH · Mirai/IoT Botnet**

> Mirai-family IoT botnet. Executes busybox payloads for DDoS bot recruitment.

Representative commands:
```
echo SHELL_TEST
```
```
busybox
```
```
uname -m || cat /proc/cpuinfo | grep -i 'model\|processor' | head -n 1
```
```
cat /proc/version
```
Source IPs: `180.93.63.2`

---

## 🌐 ASN Cluster Intelligence

| Metric | Value |
|---|---|
| Total IPs Analysed | **100** |
| Unique ASNs | **54** |
| High-Risk ASNs | **44** |
| Anon Infrastructure ASNs | **0** |

**Top Attack ASNs:**

| ASN | Provider | IPs | Risk |
|---|---|---|---|
| `AS0` |  | 15 | HIGH |
| `AS398324` | Censys, Inc. | 9 | HIGH |
| `AS15169` | Google LLC | 7 | HIGH |
| `AS25369` | Hydra Communications Ltd | 6 | HIGH |
| `AS8075` | Microsoft Corporation | 4 | HIGH |
| `AS6939` | Hurricane Electric LLC | 3 | HIGH |
| `AS47890` | UNMANAGED LTD | 3 | HIGH |
| `AS63949` | Akamai Connected Cloud | 3 | HIGH |

---

---

## 🚨 Priority Cases — Immediate Attention (103)

> Cases with auth success, command execution, or file downloads.
> Each requires individual review. Never grouped.

### 🔴 HIGH · IR-53d70698892f

| Field | Detail |
|---|---|
| **Source IP** | `193.47.62[.]148` |
| **First Seen** | 2026-12-15 00:49 |
| **Last Seen** | 2026-12-15 00:49 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `/bin/./uname -s -v -n -r -m` |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-15 00:49:51` | `cowrie.session.connect` |
| `2026-12-15 00:49:51` | `cowrie.client.version` |
| `2026-12-15 00:49:51` | `cowrie.client.kex` |
| `2026-12-15 00:49:52` | `cowrie.login.success` |
| `2026-12-15 00:49:52` | `cowrie.session.params` |
| `2026-12-15 00:49:52` | `cowrie.command.input` |
| `2026-12-15 00:49:52` | `cowrie.log.closed` |
| `2026-12-15 00:49:52` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `193.47.62[.]148` to AbuseIPDB if not already reported
- [ ] Block `193.47.62[.]148` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-64a3b3ff007c

| Field | Detail |
|---|---|
| **Source IP** | `80.94.92[.]55` |
| **First Seen** | 2026-12-15 00:51 |
| **Last Seen** | 2026-12-15 00:52 |
| **Session Duration** | 28s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_c65c206c6fcb0c8bbca2fc6f23965808_small_control'"'"' '"'"'check_c65c206c6fcb0c8bbca2fc6f23965808'"'"'', printf '\n%s|%s\n' 'check_c65c206c6fcb0c8bbca2fc6f23965808_small_control' 'check_c65c206c6fcb0c8bbca2fc6f23965808', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_c65c206c6fcb0c8bbca2fc6f23965808_small_math'"'"' "$((931*373+50))"', (931*373+50, printf '\n%s|%s\n' 'check_c65c206c6fcb0c8bbca2fc6f23965808_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-15 00:51:34` | `cowrie.session.connect` |
| `2026-12-15 00:51:35` | `cowrie.client.version` |
| `2026-12-15 00:51:35` | `cowrie.client.kex` |
| `2026-12-15 00:51:41` | `cowrie.login.success` |
| `2026-12-15 00:51:47` | `cowrie.client.size` |
| `2026-12-15 00:51:48` | `cowrie.session.params` |
| `2026-12-15 00:51:50` | `cowrie.command.input` |
| `2026-12-15 00:51:50` | `cowrie.command.input` |
| `2026-12-15 00:51:50` | `cowrie.command.input` |
| `2026-12-15 00:51:50` | `cowrie.command.input` |
| `2026-12-15 00:51:50` | `cowrie.command.input` |
| `2026-12-15 00:51:50` | `cowrie.command.input` |
| `2026-12-15 00:51:50` | `cowrie.command.input` |
| `2026-12-15 00:51:50` | `cowrie.command.input` |
| `2026-12-15 00:51:50` | `cowrie.command.input` |
| … | _26 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `80.94.92[.]55` to AbuseIPDB if not already reported
- [ ] Block `80.94.92[.]55` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-6e8a2bca4573

| Field | Detail |
|---|---|
| **Source IP** | `5.255.99[.]194` |
| **First Seen** | 2026-12-15 00:53 |
| **Last Seen** | 2026-12-15 00:53 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `uptime` |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-15 00:53:43` | `cowrie.session.connect` |
| `2026-12-15 00:53:43` | `cowrie.client.version` |
| `2026-12-15 00:53:43` | `cowrie.client.kex` |
| `2026-12-15 00:53:44` | `cowrie.login.success` |
| `2026-12-15 00:53:45` | `cowrie.session.params` |
| `2026-12-15 00:53:45` | `cowrie.command.input` |
| `2026-12-15 00:53:45` | `cowrie.log.closed` |
| `2026-12-15 00:53:45` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `5.255.99[.]194` to AbuseIPDB if not already reported
- [ ] Block `5.255.99[.]194` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-739e0a54fc22

| Field | Detail |
|---|---|
| **Source IP** | `180.93.63[.]2` |
| **First Seen** | 2026-12-15 01:06 |
| **Last Seen** | 2026-12-15 01:06 |
| **Session Duration** | 2s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `echo SHELL_TEST, busybox, uname -m || cat /proc/cpuinfo | grep -i 'model\|processor' | head -n 1, cat /proc/version` |
| **TTPs (MITRE)** | T1078 · T1083 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-15 01:06:29` | `cowrie.session.connect` |
| `2026-12-15 01:06:29` | `cowrie.login.success` |
| `2026-12-15 01:06:30` | `cowrie.session.params` |
| `2026-12-15 01:06:30` | `cowrie.command.input` |
| `2026-12-15 01:06:30` | `cowrie.command.input` |
| `2026-12-15 01:06:31` | `cowrie.command.input` |
| `2026-12-15 01:06:31` | `cowrie.command.input` |
| `2026-12-15 01:06:32` | `cowrie.log.closed` |
| `2026-12-15 01:06:32` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `180.93.63[.]2` to AbuseIPDB if not already reported
- [ ] Block `180.93.63[.]2` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-099b859c72b8

| Field | Detail |
|---|---|
| **Source IP** | `36.133.163[.]5` |
| **First Seen** | 2026-12-15 01:07 |
| **Last Seen** | 2026-12-15 01:12 |
| **Session Duration** | 305s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1105 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-15 01:07:43` | `cowrie.session.connect` |
| `2026-12-15 01:07:43` | `cowrie.client.version` |
| `2026-12-15 01:07:43` | `cowrie.client.kex` |
| `2026-12-15 01:07:48` | `cowrie.login.success` |
| `2026-12-15 01:12:48` | `cowrie.session.file_upload` |
| `2026-12-15 01:12:48` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `36.133.163[.]5` to AbuseIPDB if not already reported
- [ ] Block `36.133.163[.]5` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-0f72ca20756b

| Field | Detail |
|---|---|
| **Source IP** | `45.198.224[.]192` |
| **First Seen** | 2026-12-15 01:58 |
| **Last Seen** | 2026-12-15 01:58 |
| **Session Duration** | 4s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `echo QZ9$((3+4)), (3+4` |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-15 01:58:12` | `cowrie.session.connect` |
| `2026-12-15 01:58:12` | `cowrie.login.success` |
| `2026-12-15 01:58:13` | `cowrie.session.params` |
| `2026-12-15 01:58:13` | `cowrie.command.input` |
| `2026-12-15 01:58:13` | `cowrie.command.input` |
| `2026-12-15 01:58:17` | `cowrie.log.closed` |
| `2026-12-15 01:58:17` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `45.198.224[.]192` to AbuseIPDB if not already reported
- [ ] Block `45.198.224[.]192` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-6c2898594923

| Field | Detail |
|---|---|
| **Source IP** | `206.189.63[.]208` |
| **First Seen** | 2026-12-15 02:18 |
| **Last Seen** | 2026-12-15 02:19 |
| **Session Duration** | 47s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `uname -s -m` |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-15 02:18:17` | `cowrie.session.connect` |
| `2026-12-15 02:18:22` | `cowrie.client.version` |
| `2026-12-15 02:18:22` | `cowrie.client.kex` |
| `2026-12-15 02:18:45` | `cowrie.login.success` |
| `2026-12-15 02:18:55` | `cowrie.session.params` |
| `2026-12-15 02:18:55` | `cowrie.command.input` |
| `2026-12-15 02:19:04` | `cowrie.log.closed` |
| `2026-12-15 02:19:04` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `206.189.63[.]208` to AbuseIPDB if not already reported
- [ ] Block `206.189.63[.]208` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-2549b680ca69

| Field | Detail |
|---|---|
| **Source IP** | `35.210.239[.]143` |
| **First Seen** | 2026-12-15 02:31 |
| **Last Seen** | 2026-12-15 02:31 |
| **Session Duration** | 2s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-15 02:31:44` | `cowrie.session.connect` |
| `2026-12-15 02:31:44` | `cowrie.client.version` |
| `2026-12-15 02:31:44` | `cowrie.client.kex` |
| `2026-12-15 02:31:47` | `cowrie.login.success` |
| `2026-12-15 02:31:47` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `35.210.239[.]143` to AbuseIPDB if not already reported
- [ ] Block `35.210.239[.]143` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-e20b4794ba7e

| Field | Detail |
|---|---|
| **Source IP** | `195.178.110[.]217` |
| **First Seen** | 2026-12-15 02:51 |
| **Last Seen** | 2026-12-15 02:51 |
| **Session Duration** | 6s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_971dd155e25b5f6a1c867c0399dae25e_small_control'"'"' '"'"'check_971dd155e25b5f6a1c867c0399dae25e'"'"'', printf '\n%s|%s\n' 'check_971dd155e25b5f6a1c867c0399dae25e_small_control' 'check_971dd155e25b5f6a1c867c0399dae25e', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_971dd155e25b5f6a1c867c0399dae25e_small_math'"'"' "$((800*76+80))"', (800*76+80, printf '\n%s|%s\n' 'check_971dd155e25b5f6a1c867c0399dae25e_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-15 02:51:34` | `cowrie.session.connect` |
| `2026-12-15 02:51:34` | `cowrie.client.version` |
| `2026-12-15 02:51:34` | `cowrie.client.kex` |
| `2026-12-15 02:51:35` | `cowrie.login.success` |
| `2026-12-15 02:51:37` | `cowrie.client.size` |
| `2026-12-15 02:51:37` | `cowrie.session.params` |
| `2026-12-15 02:51:38` | `cowrie.command.input` |
| `2026-12-15 02:51:38` | `cowrie.command.input` |
| `2026-12-15 02:51:38` | `cowrie.command.input` |
| `2026-12-15 02:51:38` | `cowrie.command.input` |
| `2026-12-15 02:51:38` | `cowrie.command.input` |
| `2026-12-15 02:51:38` | `cowrie.command.input` |
| `2026-12-15 02:51:38` | `cowrie.command.input` |
| `2026-12-15 02:51:38` | `cowrie.command.input` |
| `2026-12-15 02:51:38` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `195.178.110[.]217` to AbuseIPDB if not already reported
- [ ] Block `195.178.110[.]217` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-8eacf5acdb45

| Field | Detail |
|---|---|
| **Source IP** | `195.178.110[.]217` |
| **First Seen** | 2026-12-15 02:53 |
| **Last Seen** | 2026-12-15 02:53 |
| **Session Duration** | 6s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_d4e9022f8b5c13bb51943d67a65b9813_small_control'"'"' '"'"'check_d4e9022f8b5c13bb51943d67a65b9813'"'"'', printf '\n%s|%s\n' 'check_d4e9022f8b5c13bb51943d67a65b9813_small_control' 'check_d4e9022f8b5c13bb51943d67a65b9813', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_d4e9022f8b5c13bb51943d67a65b9813_small_math'"'"' "$((668*560+89))"', (668*560+89, printf '\n%s|%s\n' 'check_d4e9022f8b5c13bb51943d67a65b9813_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-15 02:53:02` | `cowrie.session.connect` |
| `2026-12-15 02:53:02` | `cowrie.client.version` |
| `2026-12-15 02:53:02` | `cowrie.client.kex` |
| `2026-12-15 02:53:04` | `cowrie.login.success` |
| `2026-12-15 02:53:05` | `cowrie.client.size` |
| `2026-12-15 02:53:06` | `cowrie.session.params` |
| `2026-12-15 02:53:06` | `cowrie.command.input` |
| `2026-12-15 02:53:06` | `cowrie.command.input` |
| `2026-12-15 02:53:06` | `cowrie.command.input` |
| `2026-12-15 02:53:06` | `cowrie.command.input` |
| `2026-12-15 02:53:06` | `cowrie.command.input` |
| `2026-12-15 02:53:06` | `cowrie.command.input` |
| `2026-12-15 02:53:06` | `cowrie.command.input` |
| `2026-12-15 02:53:06` | `cowrie.command.input` |
| `2026-12-15 02:53:06` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `195.178.110[.]217` to AbuseIPDB if not already reported
- [ ] Block `195.178.110[.]217` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-ae8c5f2304cd

| Field | Detail |
|---|---|
| **Source IP** | `195.178.110[.]217` |
| **First Seen** | 2026-12-15 02:54 |
| **Last Seen** | 2026-12-15 02:54 |
| **Session Duration** | 6s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_898bf9a7a075fb722e7f4e4e7f2614a9_small_control'"'"' '"'"'check_898bf9a7a075fb722e7f4e4e7f2614a9'"'"'', printf '\n%s|%s\n' 'check_898bf9a7a075fb722e7f4e4e7f2614a9_small_control' 'check_898bf9a7a075fb722e7f4e4e7f2614a9', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_898bf9a7a075fb722e7f4e4e7f2614a9_small_math'"'"' "$((317*488+1))"', (317*488+1, printf '\n%s|%s\n' 'check_898bf9a7a075fb722e7f4e4e7f2614a9_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-15 02:54:31` | `cowrie.session.connect` |
| `2026-12-15 02:54:31` | `cowrie.client.version` |
| `2026-12-15 02:54:31` | `cowrie.client.kex` |
| `2026-12-15 02:54:33` | `cowrie.login.success` |
| `2026-12-15 02:54:35` | `cowrie.client.size` |
| `2026-12-15 02:54:35` | `cowrie.session.params` |
| `2026-12-15 02:54:36` | `cowrie.command.input` |
| `2026-12-15 02:54:36` | `cowrie.command.input` |
| `2026-12-15 02:54:36` | `cowrie.command.input` |
| `2026-12-15 02:54:36` | `cowrie.command.input` |
| `2026-12-15 02:54:36` | `cowrie.command.input` |
| `2026-12-15 02:54:36` | `cowrie.command.input` |
| `2026-12-15 02:54:36` | `cowrie.command.input` |
| `2026-12-15 02:54:36` | `cowrie.command.input` |
| `2026-12-15 02:54:36` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `195.178.110[.]217` to AbuseIPDB if not already reported
- [ ] Block `195.178.110[.]217` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-307729e9c228

| Field | Detail |
|---|---|
| **Source IP** | `195.178.110[.]217` |
| **First Seen** | 2026-12-15 02:56 |
| **Last Seen** | 2026-12-15 02:56 |
| **Session Duration** | 6s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_aab246a4403a66524f4667257ebcf4ea_small_control'"'"' '"'"'check_aab246a4403a66524f4667257ebcf4ea'"'"'', printf '\n%s|%s\n' 'check_aab246a4403a66524f4667257ebcf4ea_small_control' 'check_aab246a4403a66524f4667257ebcf4ea', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_aab246a4403a66524f4667257ebcf4ea_small_math'"'"' "$((828*247+49))"', (828*247+49, printf '\n%s|%s\n' 'check_aab246a4403a66524f4667257ebcf4ea_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-15 02:56:00` | `cowrie.session.connect` |
| `2026-12-15 02:56:00` | `cowrie.client.version` |
| `2026-12-15 02:56:00` | `cowrie.client.kex` |
| `2026-12-15 02:56:01` | `cowrie.login.success` |
| `2026-12-15 02:56:03` | `cowrie.client.size` |
| `2026-12-15 02:56:04` | `cowrie.session.params` |
| `2026-12-15 02:56:04` | `cowrie.command.input` |
| `2026-12-15 02:56:04` | `cowrie.command.input` |
| `2026-12-15 02:56:04` | `cowrie.command.input` |
| `2026-12-15 02:56:04` | `cowrie.command.input` |
| `2026-12-15 02:56:04` | `cowrie.command.input` |
| `2026-12-15 02:56:04` | `cowrie.command.input` |
| `2026-12-15 02:56:04` | `cowrie.command.input` |
| `2026-12-15 02:56:04` | `cowrie.command.input` |
| `2026-12-15 02:56:04` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `195.178.110[.]217` to AbuseIPDB if not already reported
- [ ] Block `195.178.110[.]217` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-d880294ee199

| Field | Detail |
|---|---|
| **Source IP** | `195.178.110[.]217` |
| **First Seen** | 2026-12-15 02:57 |
| **Last Seen** | 2026-12-15 02:57 |
| **Session Duration** | 6s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_37f25fda1447a95506be0506d6a5466f_small_control'"'"' '"'"'check_37f25fda1447a95506be0506d6a5466f'"'"'', printf '\n%s|%s\n' 'check_37f25fda1447a95506be0506d6a5466f_small_control' 'check_37f25fda1447a95506be0506d6a5466f', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_37f25fda1447a95506be0506d6a5466f_small_math'"'"' "$((365*755+64))"', (365*755+64, printf '\n%s|%s\n' 'check_37f25fda1447a95506be0506d6a5466f_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-15 02:57:28` | `cowrie.session.connect` |
| `2026-12-15 02:57:28` | `cowrie.client.version` |
| `2026-12-15 02:57:28` | `cowrie.client.kex` |
| `2026-12-15 02:57:30` | `cowrie.login.success` |
| `2026-12-15 02:57:31` | `cowrie.client.size` |
| `2026-12-15 02:57:31` | `cowrie.session.params` |
| `2026-12-15 02:57:32` | `cowrie.command.input` |
| `2026-12-15 02:57:32` | `cowrie.command.input` |
| `2026-12-15 02:57:32` | `cowrie.command.input` |
| `2026-12-15 02:57:32` | `cowrie.command.input` |
| `2026-12-15 02:57:32` | `cowrie.command.input` |
| `2026-12-15 02:57:32` | `cowrie.command.input` |
| `2026-12-15 02:57:32` | `cowrie.command.input` |
| `2026-12-15 02:57:32` | `cowrie.command.input` |
| `2026-12-15 02:57:32` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `195.178.110[.]217` to AbuseIPDB if not already reported
- [ ] Block `195.178.110[.]217` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-983569f96212

| Field | Detail |
|---|---|
| **Source IP** | `35.210.112[.]85` |
| **First Seen** | 2026-12-15 02:59 |
| **Last Seen** | 2026-12-15 02:59 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `Accept: application/json, Connection: close` |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-15 02:59:10` | `cowrie.session.connect` |
| `2026-12-15 02:59:10` | `cowrie.login.success` |
| `2026-12-15 02:59:11` | `cowrie.session.params` |
| `2026-12-15 02:59:11` | `cowrie.command.input` |
| `2026-12-15 02:59:11` | `cowrie.command.failed` |
| `2026-12-15 02:59:11` | `cowrie.command.input` |
| `2026-12-15 02:59:11` | `cowrie.command.failed` |
| `2026-12-15 02:59:11` | `cowrie.command.input` |
| `2026-12-15 02:59:11` | `cowrie.log.closed` |
| `2026-12-15 02:59:11` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `35.210.112[.]85` to AbuseIPDB if not already reported
- [ ] Block `35.210.112[.]85` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-5316008ce191

| Field | Detail |
|---|---|
| **Source IP** | `35.210.112[.]85` |
| **First Seen** | 2026-12-15 02:59 |
| **Last Seen** | 2026-12-15 02:59 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `HL:19` |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-15 02:59:11` | `cowrie.session.connect` |
| `2026-12-15 02:59:11` | `cowrie.login.success` |
| `2026-12-15 02:59:12` | `cowrie.session.params` |
| `2026-12-15 02:59:12` | `cowrie.command.input` |
| `2026-12-15 02:59:12` | `cowrie.command.failed` |
| `2026-12-15 02:59:12` | `cowrie.command.input` |
| `2026-12-15 02:59:13` | `cowrie.log.closed` |
| `2026-12-15 02:59:13` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `35.210.112[.]85` to AbuseIPDB if not already reported
- [ ] Block `35.210.112[.]85` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-fba8d117d6fa

| Field | Detail |
|---|---|
| **Source IP** | `35.210.112[.]85` |
| **First Seen** | 2026-12-15 02:59 |
| **Last Seen** | 2026-12-15 02:59 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `User-Agent: nerva/1.0, Accept-Encoding: gzip` |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-15 02:59:12` | `cowrie.session.connect` |
| `2026-12-15 02:59:12` | `cowrie.login.success` |
| `2026-12-15 02:59:12` | `cowrie.session.params` |
| `2026-12-15 02:59:12` | `cowrie.command.input` |
| `2026-12-15 02:59:12` | `cowrie.command.failed` |
| `2026-12-15 02:59:12` | `cowrie.command.input` |
| `2026-12-15 02:59:12` | `cowrie.command.failed` |
| `2026-12-15 02:59:12` | `cowrie.command.input` |
| `2026-12-15 02:59:13` | `cowrie.log.closed` |
| `2026-12-15 02:59:13` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `35.210.112[.]85` to AbuseIPDB if not already reported
- [ ] Block `35.210.112[.]85` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-ec6d8d280071

| Field | Detail |
|---|---|
| **Source IP** | `35.210.112[.]85` |
| **First Seen** | 2026-12-15 02:59 |
| **Last Seen** | 2026-12-15 02:59 |
| **Session Duration** | 5s |
| **Login Attempts** | 2 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-15 02:59:13` | `cowrie.session.connect` |
| `2026-12-15 02:59:13` | `cowrie.login.success` |
| `2026-12-15 02:59:13` | `cowrie.login.success` |
| `2026-12-15 02:59:13` | `cowrie.session.params` |
| `2026-12-15 02:59:18` | `cowrie.log.closed` |
| `2026-12-15 02:59:18` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `35.210.112[.]85` to AbuseIPDB if not already reported
- [ ] Block `35.210.112[.]85` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-e193e8006480

| Field | Detail |
|---|---|
| **Source IP** | `35.210.112[.]85` |
| **First Seen** | 2026-12-15 02:59 |
| **Last Seen** | 2026-12-15 02:59 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `User-Agent: nerva/1.0, Content-Length: 399, Content-Type: text/xml; charset=utf-8, Soapaction: , Accept-Encoding: gzip` |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-15 02:59:18` | `cowrie.session.connect` |
| `2026-12-15 02:59:18` | `cowrie.login.success` |
| `2026-12-15 02:59:19` | `cowrie.session.params` |
| `2026-12-15 02:59:19` | `cowrie.command.input` |
| `2026-12-15 02:59:19` | `cowrie.command.failed` |
| `2026-12-15 02:59:19` | `cowrie.command.input` |
| `2026-12-15 02:59:19` | `cowrie.command.failed` |
| `2026-12-15 02:59:19` | `cowrie.command.input` |
| `2026-12-15 02:59:19` | `cowrie.command.failed` |
| `2026-12-15 02:59:19` | `cowrie.command.input` |
| `2026-12-15 02:59:19` | `cowrie.command.failed` |
| `2026-12-15 02:59:19` | `cowrie.command.input` |
| `2026-12-15 02:59:19` | `cowrie.command.failed` |
| `2026-12-15 02:59:19` | `cowrie.command.input` |
| `2026-12-15 02:59:19` | `cowrie.command.input` |
| … | _12 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `35.210.112[.]85` to AbuseIPDB if not already reported
- [ ] Block `35.210.112[.]85` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-efef699a69c0

| Field | Detail |
|---|---|
| **Source IP** | `195.178.110[.]217` |
| **First Seen** | 2026-12-15 03:00 |
| **Last Seen** | 2026-12-15 03:00 |
| **Session Duration** | 6s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_5345a27050abbf38e593eabcd7a74785_small_control'"'"' '"'"'check_5345a27050abbf38e593eabcd7a74785'"'"'', printf '\n%s|%s\n' 'check_5345a27050abbf38e593eabcd7a74785_small_control' 'check_5345a27050abbf38e593eabcd7a74785', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_5345a27050abbf38e593eabcd7a74785_small_math'"'"' "$((381*954+75))"', (381*954+75, printf '\n%s|%s\n' 'check_5345a27050abbf38e593eabcd7a74785_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-15 03:00:21` | `cowrie.session.connect` |
| `2026-12-15 03:00:21` | `cowrie.client.version` |
| `2026-12-15 03:00:21` | `cowrie.client.kex` |
| `2026-12-15 03:00:22` | `cowrie.login.success` |
| `2026-12-15 03:00:23` | `cowrie.client.size` |
| `2026-12-15 03:00:24` | `cowrie.session.params` |
| `2026-12-15 03:00:24` | `cowrie.command.input` |
| `2026-12-15 03:00:24` | `cowrie.command.input` |
| `2026-12-15 03:00:24` | `cowrie.command.input` |
| `2026-12-15 03:00:24` | `cowrie.command.input` |
| `2026-12-15 03:00:24` | `cowrie.command.input` |
| `2026-12-15 03:00:24` | `cowrie.command.input` |
| `2026-12-15 03:00:24` | `cowrie.command.input` |
| `2026-12-15 03:00:24` | `cowrie.command.input` |
| `2026-12-15 03:00:24` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `195.178.110[.]217` to AbuseIPDB if not already reported
- [ ] Block `195.178.110[.]217` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-4f0dd92bcec0

| Field | Detail |
|---|---|
| **Source IP** | `195.178.110[.]217` |
| **First Seen** | 2026-12-15 03:01 |
| **Last Seen** | 2026-12-15 03:01 |
| **Session Duration** | 6s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_f819998e98c51aa2b725d0036249ca38_small_control'"'"' '"'"'check_f819998e98c51aa2b725d0036249ca38'"'"'', printf '\n%s|%s\n' 'check_f819998e98c51aa2b725d0036249ca38_small_control' 'check_f819998e98c51aa2b725d0036249ca38', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_f819998e98c51aa2b725d0036249ca38_small_math'"'"' "$((703*662+76))"', (703*662+76, printf '\n%s|%s\n' 'check_f819998e98c51aa2b725d0036249ca38_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-15 03:01:46` | `cowrie.session.connect` |
| `2026-12-15 03:01:46` | `cowrie.client.version` |
| `2026-12-15 03:01:46` | `cowrie.client.kex` |
| `2026-12-15 03:01:48` | `cowrie.login.success` |
| `2026-12-15 03:01:49` | `cowrie.client.size` |
| `2026-12-15 03:01:50` | `cowrie.session.params` |
| `2026-12-15 03:01:51` | `cowrie.command.input` |
| `2026-12-15 03:01:51` | `cowrie.command.input` |
| `2026-12-15 03:01:51` | `cowrie.command.input` |
| `2026-12-15 03:01:51` | `cowrie.command.input` |
| `2026-12-15 03:01:51` | `cowrie.command.input` |
| `2026-12-15 03:01:51` | `cowrie.command.input` |
| `2026-12-15 03:01:51` | `cowrie.command.input` |
| `2026-12-15 03:01:51` | `cowrie.command.input` |
| `2026-12-15 03:01:51` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `195.178.110[.]217` to AbuseIPDB if not already reported
- [ ] Block `195.178.110[.]217` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-4629b274b219

| Field | Detail |
|---|---|
| **Source IP** | `220.119.37[.]141` |
| **First Seen** | 2026-12-15 03:01 |
| **Last Seen** | 2026-12-15 03:01 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-15 03:01:50` | `cowrie.session.connect` |
| `2026-12-15 03:01:50` | `cowrie.client.version` |
| `2026-12-15 03:01:50` | `cowrie.client.kex` |
| `2026-12-15 03:01:51` | `cowrie.login.success` |
| `2026-12-15 03:01:51` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `220.119.37[.]141` to AbuseIPDB if not already reported
- [ ] Block `220.119.37[.]141` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-2e68bda3da07

| Field | Detail |
|---|---|
| **Source IP** | `195.178.110[.]217` |
| **First Seen** | 2026-12-15 03:03 |
| **Last Seen** | 2026-12-15 03:03 |
| **Session Duration** | 6s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_86664541fe7d0fb3e6e3d223cbfa4d88_small_control'"'"' '"'"'check_86664541fe7d0fb3e6e3d223cbfa4d88'"'"'', printf '\n%s|%s\n' 'check_86664541fe7d0fb3e6e3d223cbfa4d88_small_control' 'check_86664541fe7d0fb3e6e3d223cbfa4d88', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_86664541fe7d0fb3e6e3d223cbfa4d88_small_math'"'"' "$((509*883+69))"', (509*883+69, printf '\n%s|%s\n' 'check_86664541fe7d0fb3e6e3d223cbfa4d88_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-15 03:03:10` | `cowrie.session.connect` |
| `2026-12-15 03:03:11` | `cowrie.client.version` |
| `2026-12-15 03:03:11` | `cowrie.client.kex` |
| `2026-12-15 03:03:12` | `cowrie.login.success` |
| `2026-12-15 03:03:13` | `cowrie.client.size` |
| `2026-12-15 03:03:14` | `cowrie.session.params` |
| `2026-12-15 03:03:14` | `cowrie.command.input` |
| `2026-12-15 03:03:14` | `cowrie.command.input` |
| `2026-12-15 03:03:14` | `cowrie.command.input` |
| `2026-12-15 03:03:14` | `cowrie.command.input` |
| `2026-12-15 03:03:14` | `cowrie.command.input` |
| `2026-12-15 03:03:14` | `cowrie.command.input` |
| `2026-12-15 03:03:14` | `cowrie.command.input` |
| `2026-12-15 03:03:14` | `cowrie.command.input` |
| `2026-12-15 03:03:14` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `195.178.110[.]217` to AbuseIPDB if not already reported
- [ ] Block `195.178.110[.]217` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-6d46458d52f0

| Field | Detail |
|---|---|
| **Source IP** | `195.178.110[.]217` |
| **First Seen** | 2026-12-15 03:04 |
| **Last Seen** | 2026-12-15 03:04 |
| **Session Duration** | 6s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_c4155920ae48a0d6ad416104f7de5577_small_control'"'"' '"'"'check_c4155920ae48a0d6ad416104f7de5577'"'"'', printf '\n%s|%s\n' 'check_c4155920ae48a0d6ad416104f7de5577_small_control' 'check_c4155920ae48a0d6ad416104f7de5577', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_c4155920ae48a0d6ad416104f7de5577_small_math'"'"' "$((348*24+49))"', (348*24+49, printf '\n%s|%s\n' 'check_c4155920ae48a0d6ad416104f7de5577_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-15 03:04:35` | `cowrie.session.connect` |
| `2026-12-15 03:04:35` | `cowrie.client.version` |
| `2026-12-15 03:04:35` | `cowrie.client.kex` |
| `2026-12-15 03:04:36` | `cowrie.login.success` |
| `2026-12-15 03:04:38` | `cowrie.client.size` |
| `2026-12-15 03:04:38` | `cowrie.session.params` |
| `2026-12-15 03:04:39` | `cowrie.command.input` |
| `2026-12-15 03:04:39` | `cowrie.command.input` |
| `2026-12-15 03:04:39` | `cowrie.command.input` |
| `2026-12-15 03:04:39` | `cowrie.command.input` |
| `2026-12-15 03:04:39` | `cowrie.command.input` |
| `2026-12-15 03:04:39` | `cowrie.command.input` |
| `2026-12-15 03:04:39` | `cowrie.command.input` |
| `2026-12-15 03:04:39` | `cowrie.command.input` |
| `2026-12-15 03:04:39` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `195.178.110[.]217` to AbuseIPDB if not already reported
- [ ] Block `195.178.110[.]217` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-cd4e13ac3388

| Field | Detail |
|---|---|
| **Source IP** | `195.178.110[.]217` |
| **First Seen** | 2026-12-15 03:06 |
| **Last Seen** | 2026-12-15 03:06 |
| **Session Duration** | 6s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_930dfed7dd032205d34e50159ba5638d_small_control'"'"' '"'"'check_930dfed7dd032205d34e50159ba5638d'"'"'', printf '\n%s|%s\n' 'check_930dfed7dd032205d34e50159ba5638d_small_control' 'check_930dfed7dd032205d34e50159ba5638d', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_930dfed7dd032205d34e50159ba5638d_small_math'"'"' "$((757*825+10))"', (757*825+10, printf '\n%s|%s\n' 'check_930dfed7dd032205d34e50159ba5638d_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-15 03:06:01` | `cowrie.session.connect` |
| `2026-12-15 03:06:01` | `cowrie.client.version` |
| `2026-12-15 03:06:01` | `cowrie.client.kex` |
| `2026-12-15 03:06:02` | `cowrie.login.success` |
| `2026-12-15 03:06:04` | `cowrie.client.size` |
| `2026-12-15 03:06:04` | `cowrie.session.params` |
| `2026-12-15 03:06:05` | `cowrie.command.input` |
| `2026-12-15 03:06:05` | `cowrie.command.input` |
| `2026-12-15 03:06:05` | `cowrie.command.input` |
| `2026-12-15 03:06:05` | `cowrie.command.input` |
| `2026-12-15 03:06:05` | `cowrie.command.input` |
| `2026-12-15 03:06:05` | `cowrie.command.input` |
| `2026-12-15 03:06:05` | `cowrie.command.input` |
| `2026-12-15 03:06:05` | `cowrie.command.input` |
| `2026-12-15 03:06:05` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `195.178.110[.]217` to AbuseIPDB if not already reported
- [ ] Block `195.178.110[.]217` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-4e3bc7b3ab97

| Field | Detail |
|---|---|
| **Source IP** | `195.178.110[.]217` |
| **First Seen** | 2026-12-15 03:07 |
| **Last Seen** | 2026-12-15 03:07 |
| **Session Duration** | 6s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_2a6068e08b9f1fdacb3b8919267f00d0_small_control'"'"' '"'"'check_2a6068e08b9f1fdacb3b8919267f00d0'"'"'', printf '\n%s|%s\n' 'check_2a6068e08b9f1fdacb3b8919267f00d0_small_control' 'check_2a6068e08b9f1fdacb3b8919267f00d0', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_2a6068e08b9f1fdacb3b8919267f00d0_small_math'"'"' "$((879*92+82))"', (879*92+82, printf '\n%s|%s\n' 'check_2a6068e08b9f1fdacb3b8919267f00d0_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-15 03:07:25` | `cowrie.session.connect` |
| `2026-12-15 03:07:25` | `cowrie.client.version` |
| `2026-12-15 03:07:25` | `cowrie.client.kex` |
| `2026-12-15 03:07:27` | `cowrie.login.success` |
| `2026-12-15 03:07:29` | `cowrie.client.size` |
| `2026-12-15 03:07:29` | `cowrie.session.params` |
| `2026-12-15 03:07:30` | `cowrie.command.input` |
| `2026-12-15 03:07:30` | `cowrie.command.input` |
| `2026-12-15 03:07:30` | `cowrie.command.input` |
| `2026-12-15 03:07:30` | `cowrie.command.input` |
| `2026-12-15 03:07:30` | `cowrie.command.input` |
| `2026-12-15 03:07:30` | `cowrie.command.input` |
| `2026-12-15 03:07:30` | `cowrie.command.input` |
| `2026-12-15 03:07:30` | `cowrie.command.input` |
| `2026-12-15 03:07:30` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `195.178.110[.]217` to AbuseIPDB if not already reported
- [ ] Block `195.178.110[.]217` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### Additional priority cases (78) — compact view

| Case | Severity | Source IP | First Seen | Auth | Cmds | DL | TTPs |
|---|---|---|---|---|---|---|---|
| IR-b16446524f15 | HIGH | `195.178.110[.]217` | 2026-12-15 03:08 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-075cc50e783e | HIGH | `35.239.31[.]240` | 2026-12-15 03:09 | Y | 1 | 0 | `T1078 · T1083 · T1592` |
| IR-d268dfda2f16 | HIGH | `195.178.110[.]217` | 2026-12-15 03:10 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-09a221ac1f30 | HIGH | `195.178.110[.]217` | 2026-12-15 03:11 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-75ade47c8ba5 | HIGH | `195.178.110[.]217` | 2026-12-15 03:13 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-6d8a63855045 | HIGH | `35.210.86[.]78` | 2026-12-15 03:13 | Y | 2 | 0 | `T1078` |
| IR-4ac4ad2e1efc | HIGH | `195.178.110[.]217` | 2026-12-15 03:14 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-b0a2131251cb | HIGH | `195.178.110[.]217` | 2026-12-15 03:16 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-98d499d6ddfb | HIGH | `195.178.110[.]217` | 2026-12-15 03:17 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-806eb2658a12 | HIGH | `195.178.110[.]217` | 2026-12-15 03:18 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-aa51a4f7e654 | HIGH | `195.178.110[.]217` | 2026-12-15 03:20 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-dd629046c9b6 | HIGH | `195.178.110[.]217` | 2026-12-15 03:21 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-0b4d54f62af0 | HIGH | `195.178.110[.]217` | 2026-12-15 03:23 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-0a60dd5ff75d | HIGH | `195.178.110[.]217` | 2026-12-15 03:24 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-55afa8a93c4f | HIGH | `195.178.110[.]217` | 2026-12-15 03:25 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-0fc22fb3484f | HIGH | `195.178.110[.]217` | 2026-12-15 03:27 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-89fe5dae151d | HIGH | `195.178.110[.]217` | 2026-12-15 03:30 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-6fac1c23c096 | HIGH | `195.178.110[.]217` | 2026-12-15 03:31 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-11f90d2d8c29 | HIGH | `195.178.110[.]217` | 2026-12-15 03:32 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-6e7bbb133465 | HIGH | `195.178.110[.]217` | 2026-12-15 03:34 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-1a842c544747 | HIGH | `195.178.110[.]217` | 2026-12-15 03:35 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-744515fa7b84 | HIGH | `35.210.166[.]45` | 2026-12-15 03:36 | Y | 2 | 0 | `T1078` |
| IR-b1168a9da777 | HIGH | `195.178.110[.]217` | 2026-12-15 03:36 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-dd0d14febd7d | HIGH | `195.178.110[.]217` | 2026-12-15 03:38 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-90b35ed10407 | HIGH | `195.178.110[.]217` | 2026-12-15 03:39 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-fee00eb1e633 | HIGH | `195.178.110[.]217` | 2026-12-15 03:41 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-19539fe1cf38 | HIGH | `195.178.110[.]217` | 2026-12-15 03:42 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-1f2b8798bf66 | HIGH | `195.178.110[.]217` | 2026-12-15 03:43 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-4da62262e6c5 | HIGH | `195.178.110[.]217` | 2026-12-15 03:45 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-2f97113c0978 | HIGH | `195.178.110[.]217` | 2026-12-15 03:46 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-b01f89fcab46 | HIGH | `195.178.110[.]217` | 2026-12-15 03:48 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-9e3d9d549018 | HIGH | `195.178.110[.]217` | 2026-12-15 03:49 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-de9874f77c13 | HIGH | `5.255.99[.]194` | 2026-12-15 04:00 | Y | 1 | 0 | `T1078 · T1592` |
| IR-e02deedc5edb | HIGH | `104.244.79[.]113` | 2026-12-15 04:12 | Y | 0 | 0 | `T1078 · T1592` |
| IR-9548389dfdb5 | HIGH | `45.198.224[.]192` | 2026-12-15 04:28 | Y | 2 | 0 | `T1078` |
| IR-39dcf2cb695a | HIGH | `61.76.112[.]4` | 2026-12-15 04:57 | Y | 0 | 0 | `T1078 · T1592` |
| IR-4c101731d414 | HIGH | `74.225.156[.]91` | 2026-12-15 05:08 | Y | 9 | 0 | `T1057 · T1078 · T1083` |
| IR-0f9a218329ba | HIGH | `92.118.39[.]75` | 2026-12-15 05:08 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-63fa1a950727 | HIGH | `92.118.39[.]75` | 2026-12-15 05:10 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-9a6c2c27e141 | HIGH | `92.118.39[.]75` | 2026-12-15 05:12 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-35fcaa6e438b | HIGH | `92.118.39[.]75` | 2026-12-15 05:13 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-50320dcd64c4 | HIGH | `92.118.39[.]75` | 2026-12-15 05:15 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-d27a0f3567a2 | HIGH | `92.118.39[.]75` | 2026-12-15 05:17 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-64c288b41eb4 | HIGH | `92.118.39[.]75` | 2026-12-15 05:19 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-6cb7879a06f0 | HIGH | `92.118.39[.]75` | 2026-12-15 05:21 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-5c24eaa7be69 | HIGH | `92.118.39[.]75` | 2026-12-15 05:22 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-8745ee8bce9a | HIGH | `92.118.39[.]75` | 2026-12-15 05:24 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-6fb6956d8552 | HIGH | `92.118.39[.]75` | 2026-12-15 05:26 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-ce7fc1bf1653 | HIGH | `92.118.39[.]75` | 2026-12-15 05:27 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-654216f5ca00 | HIGH | `92.118.39[.]49` | 2026-12-15 05:29 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-28c679e64d5b | HIGH | `92.118.39[.]75` | 2026-12-15 05:29 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-19375e6d8076 | HIGH | `92.118.39[.]75` | 2026-12-15 05:31 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-dca9213349ae | HIGH | `85.216.81[.]75` | 2026-12-15 05:31 | Y | 0 | 0 | `T1078 · T1592` |
| IR-c9190aeb3da9 | HIGH | `92.118.39[.]49` | 2026-12-15 05:31 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-2bff4d46c48e | HIGH | `92.118.39[.]75` | 2026-12-15 05:33 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-ecc00c69bc6d | HIGH | `92.118.39[.]49` | 2026-12-15 05:34 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-03a86aad6c6f | HIGH | `92.118.39[.]75` | 2026-12-15 05:35 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-d71c060b4d78 | HIGH | `35.206.132[.]190` | 2026-12-15 05:36 | Y | 0 | 0 | `T1078 · T1592` |
| IR-0c81651f9fdc | HIGH | `92.118.39[.]49` | 2026-12-15 05:36 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-17d214b868a7 | HIGH | `92.118.39[.]75` | 2026-12-15 05:37 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-dfe0b90ebccf | HIGH | `92.118.39[.]75` | 2026-12-15 05:39 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-fb63f202ae42 | HIGH | `180.93.63[.]2` | 2026-12-15 05:40 | Y | 4 | 1 | `T1078 · T1105` |
| IR-e3cdfdf45be6 | HIGH | `92.118.39[.]49` | 2026-12-15 05:41 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-54484b8bb88e | HIGH | `92.118.39[.]75` | 2026-12-15 05:42 | Y | 0 | 0 | `T1078 · T1592` |
| IR-5539ce2e76bc | HIGH | `92.118.39[.]49` | 2026-12-15 05:43 | Y | 0 | 0 | `T1078 · T1592` |
| IR-7c99c565df4e | HIGH | `92.118.39[.]75` | 2026-12-15 05:50 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-acde4df36c8c | HIGH | `45.79.207[.]110` | 2026-12-15 06:40 | Y | 0 | 0 | `T1078` |
| IR-6af11a01784d | HIGH | `144.22.238[.]238` | 2026-12-15 06:41 | Y | 0 | 0 | `T1078 · T1592` |
| IR-a19c266bc527 | HIGH | `45.198.224[.]192` | 2026-12-15 06:58 | Y | 2 | 0 | `T1078` |
| IR-6bf161090bcc | HIGH | `77.239.124[.]145` | 2026-12-15 07:04 | Y | 1 | 0 | `T1078 · T1592` |
| IR-544a656a1991 | HIGH | `223.27.25[.]5` | 2026-12-15 07:18 | Y | 0 | 0 | `T1078 · T1592` |
| IR-86027dde42da | HIGH | `195.226.92[.]4` | 2026-12-15 07:25 | Y | 12 | 5 | `T1021.004 · T1059.004 · T1078` |
| IR-17898459e72d | HIGH | `5.255.99[.]194` | 2026-12-15 07:29 | Y | 1 | 0 | `T1078 · T1592` |
| IR-90eab7649478 | HIGH | `64.205.72[.]140` | 2026-12-15 07:55 | Y | 3 | 0 | `T1078` |
| IR-0571620e7bac | HIGH | `77.239.124[.]145` | 2026-12-15 08:00 | Y | 1 | 0 | `T1078 · T1592` |
| IR-197a3360c839 | HIGH | `190.253.80[.]44` | 2026-12-15 08:13 | Y | 0 | 0 | `T1078 · T1592` |
| IR-9c93e5955fe6 | HIGH | `209.99.191[.]148` | 2026-12-15 08:24 | Y | 0 | 0 | `T1078 · T1592` |
| IR-ac9c74c95751 | MEDIUM | `80.94.92[.]55` | 2026-12-15 00:48 | N | 18 | 0 | `T1059.004` |

---

## 📡 Reconnaissance Activity — Grouped by Source IP

> Repeated connect/close sessions with no auth success, commands, or downloads.
> Grouped within a 120-minute window per IP to reduce noise.

| IP | Sessions | First Seen | Last Seen | Duration | Login Attempts | TTPs | Severity |
|---|---|---|---|---|---|---|---|
| `77.239.124[.]145` | **2** | 2026-12-15 07:03 | 2026-12-15 08:12 | 0m | 1 | `T1110.001 · T1592` | 🟢 LOW |
| `77.90.185[.]14` | **2** | 2026-12-15 06:40 | 2026-12-15 08:32 | 0m | 0 | `T1592` | 🟢 LOW |
| `100.27.199[.]247` | 1 | 2026-12-15 07:45 | 2026-12-15 07:45 | 3s | 0 | `T1592` | 🟢 LOW |
| `106.12.148[.]154` | 1 | 2026-12-15 06:31 | 2026-12-15 06:33 | 120s | 0 | `T1592` | 🟢 LOW |
| `116.206.122[.]3` | 1 | 2026-12-15 04:39 | 2026-12-15 04:39 | 0s | 0 | `T1592` | 🟢 LOW |
| `118.145.242[.]127` | 1 | 2026-12-15 06:06 | 2026-12-15 06:08 | 120s | 0 | `T1592` | 🟢 LOW |
| `161.35.18[.]233` | 1 | 2026-12-15 05:19 | 2026-12-15 05:19 | 0s | 0 | `T1592` | 🟢 LOW |
| `165.22.105[.]175` | 1 | 2026-12-15 01:21 | 2026-12-15 01:23 | 120s | 0 | `T1592` | 🟢 LOW |
| `166.62.41[.]96` | 1 | 2026-12-15 04:37 | 2026-12-15 04:37 | 35s | 0 | `T1592` | 🟢 LOW |
| `180.93.63[.]2` | 1 | 2026-12-15 01:06 | 2026-12-15 01:06 | 0s | 0 | `T1592` | 🟢 LOW |
| `185.136.15[.]66` | 1 | 2026-12-15 08:01 | 2026-12-15 08:01 | 0s | 0 | `T1592` | 🟢 LOW |
| `190.253.80[.]44` | 1 | 2026-12-15 08:13 | 2026-12-15 08:13 | 0s | 0 | `T1592` | 🟢 LOW |
| `193.8.186[.]29` | 1 | 2026-12-15 07:53 | 2026-12-15 07:53 | 0s | 0 | `T1592` | 🟢 LOW |
| `195.178.110[.]217` | 1 | 2026-12-15 02:58 | 2026-12-15 02:58 | 3s | 1 | `T1110.001 · T1592` | 🟢 LOW |
| `199.165.159[.]113` | 1 | 2026-12-15 04:08 | 2026-12-15 04:08 | 0s | 0 | `T1592` | 🟢 LOW |
| `199.165.159[.]153` | 1 | 2026-12-15 01:32 | 2026-12-15 01:32 | 0s | 0 | `T1592` | 🟢 LOW |
| `206.189.63[.]208` | 1 | 2026-12-15 02:18 | 2026-12-15 02:18 | 5s | 0 | `T1592` | 🟢 LOW |
| `220.119.37[.]141` | 1 | 2026-12-15 03:01 | 2026-12-15 03:01 | 0s | 0 | `T1592` | 🟢 LOW |
| `223.27.25[.]5` | 1 | 2026-12-15 07:18 | 2026-12-15 07:18 | 0s | 0 | `T1592` | 🟢 LOW |
| `27.219.55[.]144` | 1 | 2026-12-15 04:58 | 2026-12-15 04:59 | 13s | 0 | `T1592` | 🟢 LOW |
| `3.131.220[.]121` | 1 | 2026-12-15 04:28 | 2026-12-15 04:28 | 0s | 0 | `T1592` | 🟢 LOW |
| `35.206.132[.]190` | 1 | 2026-12-15 05:36 | 2026-12-15 05:36 | 2s | 0 | `T1592` | 🟢 LOW |
| `35.210.112[.]85` | 1 | 2026-12-15 02:59 | 2026-12-15 02:59 | 0s | 0 | `T1592` | 🟢 LOW |
| `35.210.166[.]45` | 1 | 2026-12-15 03:36 | 2026-12-15 03:36 | 0s | 0 | `T1592` | 🟢 LOW |
| `35.210.239[.]143` | 1 | 2026-12-15 02:31 | 2026-12-15 02:31 | 3s | 0 | `T1592` | 🟢 LOW |
| `35.210.254[.]127` | 1 | 2026-12-15 05:56 | 2026-12-15 05:56 | 0s | 0 | `T1592` | 🟢 LOW |
| `35.210.30[.]110` | 1 | 2026-12-15 02:35 | 2026-12-15 02:35 | 0s | 0 | `T1592` | 🟢 LOW |
| `35.210.86[.]78` | 1 | 2026-12-15 03:13 | 2026-12-15 03:13 | 0s | 0 | `T1592` | 🟢 LOW |
| `35.239.31[.]240` | 1 | 2026-12-15 03:09 | 2026-12-15 03:09 | 8s | 1 | `T1110.001 · T1592` | 🟢 LOW |
| `40.119.26[.]26` | 1 | 2026-12-15 05:56 | 2026-12-15 05:56 | 10s | 0 | `T1592` | 🟢 LOW |
| `40.124.123[.]184` | 1 | 2026-12-15 05:44 | 2026-12-15 05:44 | 9s | 0 | `T1592` | 🟢 LOW |
| `45.79.207[.]110` | 1 | 2026-12-15 06:40 | 2026-12-15 06:40 | 0s | 0 | `T1592` | 🟢 LOW |
| `5.240.107[.]4` | 1 | 2026-12-15 04:42 | 2026-12-15 04:43 | 13s | 0 | `T1592` | 🟢 LOW |
| `61.58.104[.]31` | 1 | 2026-12-15 04:30 | 2026-12-15 04:30 | 18s | 0 | `T1592` | 🟢 LOW |
| `61.76.112[.]4` | 1 | 2026-12-15 04:57 | 2026-12-15 04:57 | 0s | 0 | `T1592` | 🟢 LOW |
| `64.62.197[.]167` | 1 | 2026-12-15 06:28 | 2026-12-15 06:28 | 2s | 0 | `T1592` | 🟢 LOW |
| `64.62.197[.]173` | 1 | 2026-12-15 05:11 | 2026-12-15 05:11 | 4s | 0 | `T1592` | 🟢 LOW |
| `64.62.197[.]182` | 1 | 2026-12-15 03:30 | 2026-12-15 03:30 | 2s | 0 | `T1592` | 🟢 LOW |
| `66.132.172[.]219` | 1 | 2026-12-15 02:49 | 2026-12-15 02:49 | 15s | 0 | `T1592` | 🟢 LOW |
| `66.132.172[.]40` | 1 | 2026-12-15 06:57 | 2026-12-15 06:57 | 15s | 0 | `T1592` | 🟢 LOW |
| `66.132.172[.]96` | 1 | 2026-12-15 02:47 | 2026-12-15 02:47 | 14s | 0 | `T1592` | 🟢 LOW |
| `66.132.186[.]160` | 1 | 2026-12-15 02:48 | 2026-12-15 02:48 | 15s | 0 | `T1592` | 🟢 LOW |
| `66.132.186[.]182` | 1 | 2026-12-15 02:22 | 2026-12-15 02:22 | 0s | 0 | `T1592` | 🟢 LOW |
| `66.132.186[.]198` | 1 | 2026-12-15 06:59 | 2026-12-15 06:59 | 14s | 0 | `T1592` | 🟢 LOW |
| `66.132.195[.]103` | 1 | 2026-12-15 06:48 | 2026-12-15 06:49 | 14s | 0 | `T1592` | 🟢 LOW |
| `66.132.195[.]69` | 1 | 2026-12-15 07:50 | 2026-12-15 07:50 | 15s | 0 | `T1592` | 🟢 LOW |
| `66.132.195[.]82` | 1 | 2026-12-15 06:57 | 2026-12-15 06:58 | 15s | 0 | `T1592` | 🟢 LOW |
| `66.228.62[.]150` | 1 | 2026-12-15 06:40 | 2026-12-15 06:40 | 2s | 0 | `T1592` | 🟢 LOW |
| `70.32.86[.]195` | 1 | 2026-12-15 04:23 | 2026-12-15 04:25 | 120s | 0 | `T1592` | 🟢 LOW |
| `70.32.86[.]195` | 1 | 2026-12-15 06:32 | 2026-12-15 06:34 | 120s | 0 | `T1592` | 🟢 LOW |
| `73.89.17[.]22` | 1 | 2026-12-15 05:49 | 2026-12-15 05:49 | 0s | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]120` | 1 | 2026-12-15 01:49 | 2026-12-15 01:49 | 0s | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]120` | 1 | 2026-12-15 05:32 | 2026-12-15 05:32 | 0s | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]130` | 1 | 2026-12-15 01:43 | 2026-12-15 01:43 | 0s | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]130` | 1 | 2026-12-15 06:12 | 2026-12-15 06:12 | 0s | 0 | `T1592` | 🟢 LOW |
| `77.40.61[.]93` | 1 | 2026-12-15 06:53 | 2026-12-15 06:53 | 13s | 0 | `T1592` | 🟢 LOW |
| `78.174.18[.]157` | 1 | 2026-12-15 00:51 | 2026-12-15 00:51 | 0s | 0 | `T1592` | 🟢 LOW |
| `80.94.92[.]234` | 1 | 2026-12-15 02:26 | 2026-12-15 02:26 | 0s | 0 | `T1592` | 🟢 LOW |
| `80.94.92[.]55` | 1 | 2026-12-15 00:56 | 2026-12-15 00:56 | 10s | 0 | `T1592` | 🟢 LOW |
| `85.216.81[.]75` | 1 | 2026-12-15 05:31 | 2026-12-15 05:31 | 4s | 0 | `T1592` | 🟢 LOW |
| `86.229.157[.]247` | 1 | 2026-12-15 04:26 | 2026-12-15 04:26 | 0s | 0 | `T1592` | 🟢 LOW |
| `87.251.64[.]139` | 1 | 2026-12-15 04:52 | 2026-12-15 04:52 | 0s | 0 | `T1592` | 🟢 LOW |
| `91.107.229[.]107` | 1 | 2026-12-15 03:39 | 2026-12-15 03:39 | 0s | 0 | `T1592` | 🟢 LOW |
| `91.225.162[.]251` | 1 | 2026-12-15 05:19 | 2026-12-15 05:19 | 18s | 0 | `T1592` | 🟢 LOW |
| `92.118.39[.]49` | 1 | 2026-12-15 05:38 | 2026-12-15 05:39 | 8s | 1 | `T1110.001 · T1592` | 🟢 LOW |
| `92.118.39[.]75` | 1 | 2026-12-15 05:18 | 2026-12-15 05:18 | 4s | 1 | `T1110.001 · T1592` | 🟢 LOW |
| `93.152.208[.]30` | 1 | 2026-12-15 06:26 | 2026-12-15 06:26 | 0s | 0 | `T1592` | 🟢 LOW |
| `94.102.49[.]125` | 1 | 2026-12-15 08:51 | 2026-12-15 08:51 | 0s | 0 | `T1592` | 🟢 LOW |

---

## 🦠 Malware Analysis Results (844 sample(s))

| File | Type | SHA-256 (short) | Threat Score | Severity | VT Detections |
|---|---|---|---|---|---|
| `00b374d5249b32ab298f86c2137962e6bf1f71e03c4db8e3ae169b601480d730` | Python Script | `00b374d5249b32ab...` | 66/100 | 🟡 MEDIUM | **16/73** 🔴 |
| `00deea7003eef2f30f2c84d1497a42c1f375d802ddd17bde455d5fde2a63631f` | ELF Binary (Linux executable) (x86-64 64-bit) | `00deea7003eef2f3...` | 44/100 | 🟡 MEDIUM | **37/75** 🔴 |
| `0136e2f3dda2e48ca15b2bab1027095ca15fb573294e3904a53e6913dfc62ab6` | ELF Binary (Linux executable) (MIPS 32-bit) | `0136e2f3dda2e48c...` | 64/100 | 🟡 MEDIUM | **36/75** 🔴 |
| `01ba4719c80b6fe911b091a7c05124b64eeece964e09c058ef8f9805daca546b` | Unknown binary | `01ba4719c80b6fe9...` | 0/100 | 🟢 LOW | 0/75 ✅ |
| `026cc4f630776e0c9d42905bf3e9b048fda4da68d58c66e4a2e5bb3d8a9d787c` | ELF Binary (Linux executable) (x86-64 64-bit) | `026cc4f630776e0c...` | 31/100 | 🟢 LOW | **4/75** 🔴 |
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
| `1e7c134cf160b486708c40c21f671cd6f53c7578a8047a4eb22f668476e0c4c4` | ELF Binary (Linux executable) (unknown (e_machine=0x102) 64-bit) | `1e7c134cf160b486...` | 54/100 | 🟡 MEDIUM | **35/75** 🔴 |
| `1e857af2e55f2c2a1f4bd393d3be0031ddceda70fb572ed5e7bd84bf096b4a9e` | Unknown binary | `1e857af2e55f2c2a...` | 30/100 | 🟢 LOW | Not in VT |
| `1ec20680994f17b88492809aa5d135fb463c04ec5868639c5515126e2149a240` | ELF Binary (Linux executable) (x86-64 64-bit) | `1ec20680994f17b8...` | 34/100 | 🟢 LOW | **10/75** 🔴 |
| `1ed8ba8b6936fd378c18a7aafeef6db8575f8ce679ab93ae7c1b36493f7bd65b` | ELF Binary (Linux executable) (MIPS 32-bit) | `1ed8ba8b6936fd37...` | 44/100 | 🟡 MEDIUM | **36/75** 🔴 |
| `1eecf2377d20768c28d741e21affaa53cf26db0d083efdbf43a92fa938b7e4be` | ELF Binary (Linux executable) (ARM 32-bit) | `1eecf2377d20768c...` | 43/100 | 🟡 MEDIUM | **34/75** 🔴 |
| `1ef0eb60318495dd0cb100fc828f28237d487b800605c7cc54155cf34582598b` | ELF Binary (Linux executable) (x86-64 64-bit) | `1ef0eb60318495dd...` | 38/100 | 🟢 LOW | **21/75** 🔴 |
| `1ff7c192f591fe63fae453eb8a91da94b276376d3880e3078c3c5a20ba6b45ab` | ELF Binary (Linux executable) (x86-64 64-bit) | `1ff7c192f591fe63...` | 46/100 | 🟡 MEDIUM | **40/75** 🔴 |
| `20260630-221457-3e8812e60d6c-0-redir__home_20230724T164419` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20260630-221457-3e8812e60d6c-0-redir__home_20600609T164419` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20260630-221457-3e8812e60d6c-0-redir__home_uuid_1_00000000_0000_0000_0000_000000000000` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20260713-144928-0dd2c2474d24-0-redir__home_MSMQ_poc` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20260713-144929-0dd2c2474d24-0-redir__home_20230724T164419` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20260713-144929-0dd2c2474d24-0-redir__home_20600609T164419` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20260713-144929-0dd2c2474d24-0-redir__home_uuid_1_00000000_0000_0000_0000_000000000000` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20260719-133120-1bcffc78eeca-0-redir__home_20230724T164419` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20260719-133120-1bcffc78eeca-0-redir__home_20600609T164419` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20260719-133120-1bcffc78eeca-0-redir__home_MSMQ_poc` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20260719-133120-1bcffc78eeca-0-redir__home_uuid_1_00000000_0000_0000_0000_000000000000` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20260801-061430-edcaf401de58-0-redir__home_20600609T164419` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20260801-061430-edcaf401de58-0-redir__home_uuid_1_00000000_0000_0000_0000_000000000000` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20260807-060110-c733cc2a6a9b-0-redir__home_20230724T164419` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20260807-060110-c733cc2a6a9b-0-redir__home_20600609T164419` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20260807-060110-c733cc2a6a9b-0-redir__home_MSMQ_poc` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20260821-001551-338449f07075-0-redir__home_20230724T164419` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20260821-001551-338449f07075-0-redir__home_20600609T164419` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20260821-001551-338449f07075-0-redir__home_MSMQ_poc` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20260821-001551-338449f07075-0-redir__home_uuid_1_00000000_0000_0000_0000_000000000000` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20260829-070814-1e3fd1472a75-0-redir__home_20230724T164419` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20260829-070814-1e3fd1472a75-0-redir__home_20600609T164419` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20260829-070814-1e3fd1472a75-0-redir__home_MSMQ_poc` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20260829-070814-1e3fd1472a75-0-redir__home_uuid_1_00000000_0000_0000_0000_000000000000` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20260913-011104-f5ed7ce067ce-0-redir__home_20230724T164419` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20260913-011104-f5ed7ce067ce-0-redir__home_MSMQ_poc` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20260913-011104-f5ed7ce067ce-0-redir__home_uuid_1_00000000_0000_0000_0000_000000000000` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20260920-003037-b88cc1613267-0-redir__home_20600609T164419` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20260920-003037-b88cc1613267-0-redir__home_MSMQ_poc` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20260920-003037-b88cc1613267-0-redir__home_uuid_1_00000000_0000_0000_0000_000000000000` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20260927-145506-d03196a77e63-1-redir__home_agent__ssh_authorized_keys` | Unknown binary | `a8460f446be54041...` | 12/100 | 🟢 LOW | **32/75** 🔴 |
| `20261008-145415-23c1b0a0025f-1-redir__root__ssh_authorized_keys` | Unknown binary | `a8460f446be54041...` | 12/100 | 🟢 LOW | **32/75** 🔴 |
| `20261009-100311-4d516f02cba6-0-redir__tmp_lmaoxx` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20261019-185426-081336a62cf7-1-redir__home_rita__ssh_authorized_keys` | Unknown binary | `a8460f446be54041...` | 12/100 | 🟢 LOW | **32/75** 🔴 |
| `20261019-225429-8362bcca82fc-1-redir__home_frontend__ssh_authorized_keys` | Unknown binary | `a8460f446be54041...` | 12/100 | 🟢 LOW | **32/75** 🔴 |
| `20261025-185437_sftp__root__5233262310663267715_sshd` | ELF Binary (Linux executable) (x86-64 64-bit) | `d16bffbd3ba31504...` | 45/100 | 🟡 MEDIUM | **39/74** 🔴 |
| `20261104-221051-7938b165b97e-0-redir__home_20230724T164419` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20261104-221051-7938b165b97e-0-redir__home_20600609T164419` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20261104-221051-7938b165b97e-0-redir__home_MSMQ_poc` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20261106-175451-3c25612f55b3-0-redir__home_20230724T164419` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20261106-175451-3c25612f55b3-0-redir__home_20600609T164419` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20261106-175451-3c25612f55b3-0-redir__home_MSMQ_poc` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20261106-175451-3c25612f55b3-0-redir__home_uuid_1_00000000_0000_0000_0000_000000000000` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20261107-105429_sftp__root__16` | ELF Binary (Linux executable) (x86-64 64-bit) | `f609b7d911ffd85f...` | 44/100 | 🟡 MEDIUM | **35/75** 🔴 |
| `20261108-005209_sftp__dev_shm__16` | ELF Binary (Linux executable) (x86-64 64-bit) | `8e9db283c40447a6...` | 43/100 | 🟡 MEDIUM | **34/75** 🔴 |
| `20261109-005416_sftp__dev_shm__16` | ELF Binary (Linux executable) (x86-64 64-bit) | `fdc54d0e4bf1fa52...` | 44/100 | 🟡 MEDIUM | **35/75** 🔴 |
| `20261109-040344-27e7ba64863a-0-redir__dev__b` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20261109-040344-27e7ba64863a-0-redir__dev_shm__b` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20261109-040344-27e7ba64863a-0-redir__etc__b` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20261109-040344-27e7ba64863a-0-redir__mnt__b` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20261109-040344-27e7ba64863a-0-redir__tmp__b` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20261109-040344-27e7ba64863a-0-redir__var__b` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20261109-040344-27e7ba64863a-0-redir__var_run__b` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20261109-040344-27e7ba64863a-0-redir__var_tmp__b` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20261109-040345-27e7ba64863a-0-redir__boot__b` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20261109-040345-27e7ba64863a-0-redir__home__k` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20261109-040345-27e7ba64863a-0-redir__usr__b` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20261109-040346-27e7ba64863a-0-redir__home__d` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20261109-165646-51c0c30a4d88-0-redir__mnt_7` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20261109-201346-4825ad25369c-0-redir__boot__b` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20261109-201346-4825ad25369c-0-redir__dev__b` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20261109-201346-4825ad25369c-0-redir__dev_shm__b` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20261109-201346-4825ad25369c-0-redir__home__b` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20261109-201346-4825ad25369c-0-redir__home__k` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20261109-201346-4825ad25369c-0-redir__mnt__b` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20261109-201346-4825ad25369c-0-redir__tmp__b` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20261109-201346-4825ad25369c-0-redir__usr__b` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20261109-201346-4825ad25369c-0-redir__var__b` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20261109-201346-4825ad25369c-0-redir__var_run__b` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20261109-201346-4825ad25369c-0-redir__var_tmp__b` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20261109-203632-372bc8ada403-0-redir__boot__b` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20261109-203632-372bc8ada403-0-redir__dev_shm__b` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20261109-203632-372bc8ada403-0-redir__etc__b` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20261109-203632-372bc8ada403-0-redir__home__b` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20261109-203632-372bc8ada403-0-redir__home__k` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20261109-203632-372bc8ada403-0-redir__mnt__b` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20261109-203632-372bc8ada403-0-redir__tmp__b` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20261109-203632-372bc8ada403-0-redir__usr__b` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20261109-203632-372bc8ada403-0-redir__var__b` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20261109-203632-372bc8ada403-0-redir__var_run__b` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20261109-203632-372bc8ada403-0-redir__var_tmp__b` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20261109-224501-d46112a542ed-0-redir__boot__b` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20261109-224501-d46112a542ed-0-redir__dev__b` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20261109-224501-d46112a542ed-0-redir__dev_shm__b` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20261109-224501-d46112a542ed-0-redir__etc__b` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20261109-224501-d46112a542ed-0-redir__home__k` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20261109-224501-d46112a542ed-0-redir__mnt__b` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20261109-224501-d46112a542ed-0-redir__tmp__b` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20261109-224501-d46112a542ed-0-redir__usr__b` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20261109-224501-d46112a542ed-0-redir__var__b` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20261109-224501-d46112a542ed-0-redir__var_run__b` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20261109-224501-d46112a542ed-0-redir__var_tmp__b` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20261110-043100-8831e91a1437-0-redir__boot__b` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20261110-043100-8831e91a1437-0-redir__dev_shm__b` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20261110-043100-8831e91a1437-0-redir__etc__b` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20261110-043100-8831e91a1437-0-redir__home__b` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20261110-043100-8831e91a1437-0-redir__home__k` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20261110-043100-8831e91a1437-0-redir__mnt__b` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20261110-043100-8831e91a1437-0-redir__tmp__b` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20261110-043100-8831e91a1437-0-redir__usr__b` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20261110-043100-8831e91a1437-0-redir__var__b` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20261110-043100-8831e91a1437-0-redir__var_run__b` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20261110-043100-8831e91a1437-0-redir__var_tmp__b` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20261110-170207-d5ab2615a19e-0-redir__dev__b` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20261110-170207-d5ab2615a19e-0-redir__dev_shm__b` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20261110-170207-d5ab2615a19e-0-redir__etc__b` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20261110-170207-d5ab2615a19e-0-redir__home__k` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20261110-170207-d5ab2615a19e-0-redir__mnt__b` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20261110-170207-d5ab2615a19e-0-redir__tmp__b` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20261110-170207-d5ab2615a19e-0-redir__usr__b` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20261110-170207-d5ab2615a19e-0-redir__var__b` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20261110-170207-d5ab2615a19e-0-redir__var_run__b` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20261110-170207-d5ab2615a19e-0-redir__var_tmp__b` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20261117-070122-2beba145e576-0-redir__home_20230724T164419` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20261117-070122-2beba145e576-0-redir__home_20600609T164419` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20261117-070122-2beba145e576-0-redir__home_MSMQ_poc` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20261117-070122-2beba145e576-0-redir__home_uuid_1_00000000_0000_0000_0000_000000000000` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20261119-051200-cd2f1c54f08c-0-redir__home_20230724T164419` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20261119-051200-cd2f1c54f08c-0-redir__home_20600609T164419` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20261119-051200-cd2f1c54f08c-0-redir__home_MSMQ_poc` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20261119-051200-cd2f1c54f08c-0-redir__home_uuid_1_00000000_0000_0000_0000_000000000000` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20261120-105328_sftp__root__6205809763167097198_sshd` | ELF Binary (Linux executable) (x86-64 64-bit) | `63dd77ad3b416ec0...` | 44/100 | 🟡 MEDIUM | **37/75** 🔴 |
| `20261122-105356_sftp__root__250747281266903855_sshd` | ELF Binary (Linux executable) (x86-64 64-bit) | `c81b72a01d7d2a0e...` | 46/100 | 🟡 MEDIUM | **42/75** 🔴 |
| `20261124-145823-adfbb1cdc6c6-0-redir__tmp_imds_py` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20261126-103138-5cd5e8cf9f92-0-redir__tmp_wh_sh` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20261127-224254-7953becb1bff-0-redir__dev__nippon` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20261127-224254-7953becb1bff-0-redir__dev_dvrHelper` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20261209-174441-0004850159d3-0-redir__etc_systemd_system_bot_service` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `20bf791cbff215fbf7a1aa7cc5c50f4ff39f06ae4823e898dc6d885fa4b79b87` | Unknown binary | `20bf791cbff215fb...` | 0/100 | 🟢 LOW | 0/75 ✅ |
| `20d4672f40c452d53b41227f669c481703677e302954c52158515f7003d2fb27` | ELF Binary (Linux executable) (ARM 32-bit) | `20d4672f40c452d5...` | 86/100 | 🔴 HIGH | **41/75** 🔴 |
| `21e99667e2f0e73d12aae89f8cabd338426ab1fe4ce828ec93c07de615ef754c` | ELF Binary (Linux executable) (AArch64 64-bit) | `21e99667e2f0e73d...` | 64/100 | 🟡 MEDIUM | **36/75** 🔴 |
| `24c6257e3d107cee1ab5ad97495bb06298c9ae917d3edfe7435b027609078c4f` | Unknown binary | `24c6257e3d107cee...` | 10/100 | 🟢 LOW | **1/75** 🔴 |
| `25ab82b4c64b0cb8e7d7ca400f593943e3e6eb7a9be5830e5e40c42588aec2ac` | Unknown binary | `25ab82b4c64b0cb8...` | 0/100 | 🟢 LOW | Not in VT |
| `27d205dc183ea2fad0e55e10b206404be20908e39a74569ff99182d7326ed9c0` | ELF Binary (Linux executable) (x86-64 64-bit) | `27d205dc183ea2fa...` | 45/100 | 🟡 MEDIUM | **39/74** 🔴 |
| `281b6748325cd5ae11a81ab0177f800d37dc709ed1348baa3e15a39d4fd81fc0` | Shell Script | `281b6748325cd5ae...` | 74/100 | 🔴 HIGH | **10/73** 🔴 |
| `287962211de7bcadb39f7576732438b43ee6aab420ec23c29a9d12a8151a547f` | ELF Binary (Linux executable) (x86 32-bit) | `287962211de7bcad...` | 45/100 | 🟡 MEDIUM | **38/74** 🔴 |
| `289fd4a7a10aaf8aa313ab80cc170018fc662d0a7d034a3b92b9d3d3945b0736` | ELF Binary (Linux executable) (x86-64 64-bit) | `289fd4a7a10aaf8a...` | 45/100 | 🟡 MEDIUM | **39/75** 🔴 |
| `2a39d592018600e4b3db2caed6cdaa8c651d3dacbebf8ac1f0960e493843c435` | ELF Binary (Linux executable) (x86-64 64-bit) | `2a39d592018600e4...` | 46/100 | 🟡 MEDIUM | **42/75** 🔴 |
| `2ac2e964c4d28cb46f1c219fe8c2a43895cf28c653e5fb236fad0c88911f7fd8` | Shell Script | `2ac2e964c4d28cb4...` | 55/100 | 🟡 MEDIUM | **12/72** 🔴 |
| `2bd2ab1d4b75aa2b4eed1af697188b8bce35a882faf4335cb4fafc2847197995` | ELF Binary (Linux executable) (unknown (e_machine=0x04) 32-bit) | `2bd2ab1d4b75aa2b...` | 50/100 | 🟡 MEDIUM | **27/75** 🔴 |
| `2c11e0112a88768036cb6dd4e0a6a77af2969f7132b69aa147862496dcb39fbe` | ELF Binary (Linux executable) (x86-64 64-bit) | `2c11e0112a887680...` | 30/100 | 🟢 LOW | 0/75 ✅ |
| `2f206563640dd66a743ffd493ce0e3c31a8fc5a24b9f5d2b540fc22d45c13d66` | ELF Binary (Linux executable) (x86 32-bit) | `2f206563640dd66a...` | 45/100 | 🟡 MEDIUM | **39/75** 🔴 |
| `30201674d6926d471a4039f9968be90f27a30f64097eca078f2a8ff320d7f0a7` | Bash Script | `30201674d6926d47...` | 63/100 | 🟡 MEDIUM | **34/75** 🔴 |
| `30e0cb05a8c207c4084adaeb2906cbb8119b3d638999a73d4635e333e09cc0f6` | ELF Binary (Linux executable) (ARM 32-bit) | `30e0cb05a8c207c4...` | 86/100 | 🔴 HIGH | **42/75** 🔴 |
| `31384110975802292bbfa8301113a4bb857cc1acb8b820e5459eab283646d79a` | ELF Binary (Linux executable) (x86-64 64-bit) | `3138411097580229...` | 45/100 | 🟡 MEDIUM | **39/75** 🔴 |
| `31d4181843b1ed10a7e7cb3f108f6d6c50a7a4452ee52ddacabe8ca77260615e` | Bash Script | `31d4181843b1ed10...` | 56/100 | 🟡 MEDIUM | **16/75** 🔴 |
| `32995ee3a0858c8c7f5594aa1bb4d38de616d66d60b920c5ffefe9bb41fccf38` | Unknown binary | `32995ee3a0858c8c...` | 18/100 | 🟢 LOW | **21/75** 🔴 |
| `3552f719a379865960a169e2dacea968f4e8f46bd31907f2f89df431d09d9d9e` | ELF Binary (Linux executable) (x86-64 64-bit) | `3552f719a3798659...` | 46/100 | 🟡 MEDIUM | **41/75** 🔴 |
| `3625cfdcd6d434bfa672753ef4b197df8a01388d220bafc9edfa2d0d29c7fcef` | ELF Binary (Linux executable) (x86-64 64-bit) | `3625cfdcd6d434bf...` | 46/100 | 🟡 MEDIUM | **40/75** 🔴 |
| `3625d068896953595e75df328676a08bc071977ac1ff95d44b745bbcb7018c6f` | ELF Binary (Linux executable) (ARM 32-bit) | `3625d06889695359...` | 44/100 | 🟡 MEDIUM | **35/74** 🔴 |
| `3644ec3990ecae5fd2187e5bf75c9e30e970c2fb232d5c0114350802b8661231` | Unknown binary | `3644ec3990ecae5f...` | 0/100 | 🟢 LOW | 0/74 ✅ |
| `364f6761862e789ae340cf92caca2f55bb3130846071546d717dc93173526242` | Bash Script | `364f6761862e789a...` | 58/100 | 🟡 MEDIUM | **21/75** 🔴 |
| `36e70b9c5271aefeb3e4b4bc0eff8e81683f0ddfea4deed55dbc4cc0567ca179` | ELF Binary (Linux executable) (x86-64 64-bit) | `36e70b9c5271aefe...` | 46/100 | 🟡 MEDIUM | **40/75** 🔴 |
| `36fc4d5ed8fa4c31a5f17aba983958388fae85a9c03dbc1b43011ff77185f522` | ELF Binary (Linux executable) (x86-64 64-bit) | `36fc4d5ed8fa4c31...` | 42/100 | 🟡 MEDIUM | **31/75** 🔴 |
| `378d2c4805956c99701a68bc06c815ca60cd73d0bf2c675a1090ecfea1aa5156` | ELF Binary (Linux executable) (ARM 32-bit) | `378d2c4805956c99...` | 86/100 | 🔴 HIGH | **40/75** 🔴 |
| `382cabe7fb30d763748a2dcdc4629a46e10d5b8ac0303987293f55c6f3b339e7` | Unknown binary | `382cabe7fb30d763...` | 0/100 | 🟢 LOW | Not in VT |
| `3968de7168701c8663bc5ff32768a83db435de79b1d08c12a05d423b3d108c61` | ELF Binary (Linux executable) (AArch64 64-bit) | `3968de7168701c86...` | 33/100 | 🟢 LOW | **9/74** 🔴 |
| `3a713c5ce832c00a959f2603dd757e453c5b4b01b3d2f528ee4636db8c012777` | ELF Binary (Linux executable) (AArch64 64-bit) | `3a713c5ce832c00a...` | 40/100 | 🟡 MEDIUM | **26/75** 🔴 |
| `3ad4623159f9ed44faf44b3881af95d4f363d76416958a6529bda733faff96da` | ELF Binary (Linux executable) (MIPS 32-bit) | `3ad4623159f9ed44...` | 30/100 | 🟢 LOW | Not in VT |
| `3ad48bae18b7ea8e7ffe3608b6eeaa4673b6ff47e9e6a21def774eecba66364a` | ELF Binary (Linux executable) (x86 32-bit) | `3ad48bae18b7ea8e...` | 86/100 | 🔴 HIGH | **40/74** 🔴 |
| `3d45b21019c355301c08b9670ccbc5c2b5df4ca9c1ead11e49229eb2737bd4bc` | Unknown binary | `3d45b21019c35530...` | 0/100 | 🟢 LOW | Not in VT |
| `3dafebce7434991783231e900ba15d6e07dcc289b5cdcd1591917e1b1f5c7271` | Bash Script | `3dafebce74349917...` | 59/100 | 🟡 MEDIUM | **23/75** 🔴 |
| `3e5586f6993bed97ae83472729a872385ddfde061e3c9eed7fbdeb401b738fde` | ELF Binary (Linux executable) (ARM 32-bit) | `3e5586f6993bed97...` | 85/100 | 🔴 HIGH | **39/75** 🔴 |
| `3e724458a4b817aad81a70746f397fc4830da3ab02d465f53dcf8e6af9a8391e` | ELF Binary (Linux executable) (ARM 32-bit) | `3e724458a4b817aa...` | 86/100 | 🔴 HIGH | **40/75** 🔴 |
| `3eab3901798ec748895b2dca4b8762aec553d2966112999c60061d4599b599a0` | ELF Binary (Linux executable) (x86 32-bit) | `3eab3901798ec748...` | 44/100 | 🟡 MEDIUM | **35/75** 🔴 |
| `3f17516cc8a591208afb7c49e156643dee6428a238b1d50a7be0443f4a866d24` | Shell Script | `3f17516cc8a59120...` | 71/100 | 🔴 HIGH | **3/75** 🔴 |
| `3f3a11bafabb1a35db913cfe51995f2e357d049e268860175876ae5a93d23892` | Bash Script | `3f3a11bafabb1a35...` | 69/100 | 🟡 MEDIUM | **23/75** 🔴 |
| `3f3bf218089d1488617d37f8a5116bb2791eb39ce06a1b5bc9a4cdfe5e94dd39` | ELF Binary (Linux executable) (RISC-V 64-bit) | `3f3bf218089d1488...` | 43/100 | 🟡 MEDIUM | **34/74** 🔴 |
| `3fec53dd698970ed0dec1ce1557818403acc6e0044df1a0f424f14fc45e7fe23` | ELF Binary (Linux executable) (unknown (e_machine=0x04) 32-bit) | `3fec53dd698970ed...` | 86/100 | 🔴 HIGH | **39/73** 🔴 |
| `40db9279ba409757c074048529be5bf8f141fa022489a965792e7f7de2223b78` | ELF Binary (Linux executable) (ARM 32-bit) | `40db9279ba409757...` | 64/100 | 🟡 MEDIUM | **35/75** 🔴 |
| `42390022ffee42dc52a3e497721342ee32cd5b3fe8d5af54709deb1eeca89151` | Unknown binary | `42390022ffee42dc...` | 55/100 | 🟡 MEDIUM | **39/75** 🔴 |
| `434b4bd4fa61e03e74cb82fbeaa2e75b80c0bfb42a7ef916a71375267cd6a5c2` | ELF Binary (Linux executable) (x86-64 64-bit) | `434b4bd4fa61e03e...` | 45/100 | 🟡 MEDIUM | **38/75** 🔴 |
| `44272f1f153709662b3b973e7b4a601df852e7eae3dd9a22661860394889b1eb` | ELF Binary (Linux executable) (x86 32-bit) | `44272f1f15370966...` | 38/100 | 🟢 LOW | **22/75** 🔴 |
| `44689d3e1a7f460db2ecc14351c171f4910721257f83024c63cbc07f4e2b977c` | ELF Binary (Linux executable) (x86-64 64-bit) | `44689d3e1a7f460d...` | 41/100 | 🟡 MEDIUM | **29/75** 🔴 |
| `4481c88954298a5e5e0f0d70cd011644e8442e1aeb0ce42cc3c8b4d51a637f02` | ELF Binary (Linux executable) (ARM 32-bit) | `4481c88954298a5e...` | 51/100 | 🟡 MEDIUM | **28/75** 🔴 |
| `44fcd7a6a61dd418b64fd2fa3e0048d139740bf74a77d261a6900e24609e83f6` | ELF Binary (Linux executable) (x86 32-bit) | `44fcd7a6a61dd418...` | 40/100 | 🟡 MEDIUM | **25/75** 🔴 |
| `45075a965b00a8f0248dd4f40ea3621d58cefad5329ac86bf42caacc95729090` | ELF Binary (Linux executable) (ARM 32-bit) | `45075a965b00a8f0...` | 56/100 | 🟡 MEDIUM | **40/75** 🔴 |
| `458d7842b8088eef0dfcfb7b03c3f796e0b774cd970c6799dcb140dedb1e5756` | ELF Binary (Linux executable) (x86-64 64-bit) | `458d7842b8088eef...` | 30/100 | 🟢 LOW | Not in VT |
| `46c10cf65045f2aef700bac3f5deb50470b24fb017995bc977185fc100bbdaf7` | ELF Binary (Linux executable) (ARM 32-bit) | `46c10cf65045f2ae...` | 42/100 | 🟡 MEDIUM | **31/75** 🔴 |
| `46e6ed3b45fdf4a7a94e0249204453a6f83fdc10eae6828f053477aec2a2032c` | Unknown binary | `46e6ed3b45fdf4a7...` | 0/100 | 🟢 LOW | 0/75 ✅ |
| `4714c4c2a345cb6eac9d5be5bf7c9c633234a24bd2ba43f88de2526a5d1bc450` | ELF Binary (Linux executable) (unknown (e_machine=0x2a) 32-bit) | `4714c4c2a345cb6e...` | 42/100 | 🟡 MEDIUM | **32/75** 🔴 |
| `474f623e80f175b5b2045f46532d5fbeb901ab2c578b0e71b181e57a3d98ad83` | Bash Script | `474f623e80f175b5...` | 55/100 | 🟡 MEDIUM | **14/75** 🔴 |
| `4756c00dfa749f3fdf3a687a464632d692da370fd159c78b3ed70cad32192555` | ELF Binary (Linux executable) (ARM 32-bit) | `4756c00dfa749f3f...` | 43/100 | 🟡 MEDIUM | **34/75** 🔴 |
| `47b268c21591069bfe4099833ad66b8138a53ab2dcb866e040d466aee1f8624c` | ELF Binary (Linux executable) (x86-64 64-bit) | `47b268c21591069b...` | 45/100 | 🟡 MEDIUM | **37/74** 🔴 |
| `488cd4b95923b20587debbd1a747d9e04b85b3ff2b274e36660401e194576626` | ELF Binary (Linux executable) (ARM 32-bit) | `488cd4b95923b205...` | 87/100 | 🔴 HIGH | **43/74** 🔴 |
| `494ab0439cd9a373aca71bf5107e0718a9e14b9b805632835c99c42b88a50984` | ELF Binary (Linux executable) (x86 32-bit) | `494ab0439cd9a373...` | 52/100 | 🟡 MEDIUM | **32/75** 🔴 |
| `4a1349dfc0edd9acaaef62d11e4a3cde0ab4bc97db9cc8f993fa83f9de188f13` | Shell Script | `4a1349dfc0edd9ac...` | 50/100 | 🟡 MEDIUM | **26/75** 🔴 |
| `4a4d6a1bd2b2eaca1d2b8dc02f7210061d069b7bde268ec6c0289f3535c681b7` | Unknown binary | `4a4d6a1bd2b2eaca...` | 0/100 | 🟢 LOW | Not in VT |
| `4b54fc4e6f53c261daa502bbef8c08de4c7cbf2f92f94a2d5c2ce41225361e8b` | Unknown binary | `4b54fc4e6f53c261...` | 0/100 | 🟢 LOW | 0/74 ✅ |
| `4bc714131d389964606d473f119bda142164d1ad589cfc2acb7ed63575c4f37d` | Unknown binary | `4bc714131d389964...` | 0/100 | 🟢 LOW | 0/74 ✅ |
| `4c3c2e01b3418659c8e05b8b93986ecb08c675f610f26bcd3471aaebbdd6849e` | ELF Binary (Linux executable) (unknown (e_machine=0x2a) 32-bit) | `4c3c2e01b3418659...` | 55/100 | 🟡 MEDIUM | **38/75** 🔴 |
| `4c463687adab59995dc46225c0df38a12da6ffd828b1a46a162e75ba604897ad` | ELF Binary (Linux executable) (ARM 32-bit) | `4c463687adab5999...` | 87/100 | 🔴 HIGH | **42/74** 🔴 |
| `4c9fbc49a110945822d0417d93159ff42700db00783697b500174b7d3fb9a8e3` | Bash Script | `4c9fbc49a1109458...` | 66/100 | 🟡 MEDIUM | **40/75** 🔴 |
| `4cd88f5819fa89655b2f1c55312d25acea99bc0c276fce6969ee2c306bf9dc61` | ELF Binary (Linux executable) (ARM 32-bit) | `4cd88f5819fa8965...` | 40/100 | 🟡 MEDIUM | Not in VT |
| `4d69afe32d396ef8edfb757361c6b7230c36fa76abd0b4ed44b63d16e5e3efc9` | ELF Binary (Linux executable) (x86-64 64-bit) | `4d69afe32d396ef8...` | 46/100 | 🟡 MEDIUM | **40/75** 🔴 |
| `4e0618541b8213d6b93fbe491d53094242da39f1a3d8fb6edc9687af13b4de60` | Shell Script | `4e0618541b8213d6...` | 60/100 | 🟡 MEDIUM | **27/75** 🔴 |
| `51228996cf0280efc9b4c45d499e8527029667335b7b26951990feac7f22595a` | ELF Binary (Linux executable) (x86 32-bit) | `51228996cf0280ef...` | 44/100 | 🟡 MEDIUM | **35/75** 🔴 |
| `51caf63a51a28343a2766566ece2c8d83725de5000c5420ccf491bb5bf2ebe39` | ELF Binary (Linux executable) (ARM 32-bit) | `51caf63a51a28343...` | 86/100 | 🔴 HIGH | **40/75** 🔴 |
| `52038cfc082ec409184c9a6a13956416a79adbd0b14976c0c7fd461b1051941f` | ELF Binary (Linux executable) (x86-64 64-bit) | `52038cfc082ec409...` | 35/100 | 🟢 LOW | **13/75** 🔴 |
| `526c830542c17e6883da850de8dc2c3c2ffc35b446f33c61892b193e50f8d8ed` | ELF Binary (Linux executable) (x86-64 64-bit) | `526c830542c17e68...` | 54/100 | 🟡 MEDIUM | **37/75** 🔴 |
| `52996f9d9cbdf0ab4c83a465fcea2839e73d3356a298a8e9f7a96cc9b6e70126` | Unknown binary | `52996f9d9cbdf0ab...` | 0/100 | 🟢 LOW | 0/75 ✅ |
| `5348b12f049d86c5306ad9ea227b8483155183cb2a535c25b5c587c4c2491923` | ELF Binary (Linux executable) (x86-64 64-bit) | `5348b12f049d86c5...` | 46/100 | 🟡 MEDIUM | **41/75** 🔴 |
| `5361e27991d07d66fadbf106e4e847f5418be99e4cef7b71b9928e980000dea6` | Unknown binary | `5361e27991d07d66...` | 0/100 | 🟢 LOW | Not in VT |
| `5492f9606bf12add8b8414b224e8272b7d422baedbd951e8874a4bda0cb716bc` | ELF Binary (Linux executable) (ARM 32-bit) | `5492f9606bf12add...` | 51/100 | 🟡 MEDIUM | **28/75** 🔴 |
| `54ba0ca58afb1889431f35b392ef1f1527abc67ed8b8b494de3da6323203073b` | ELF Binary (Linux executable) (x86-64 64-bit) | `54ba0ca58afb1889...` | 46/100 | 🟡 MEDIUM | **40/75** 🔴 |
| `561b9327e87addc615ec1c93342af9227faf8bc904218ad513cf86b8ff26a467` | Shell Script | `561b9327e87addc6...` | 59/100 | 🟡 MEDIUM | **23/75** 🔴 |
| `564f7e8019a6ea70991e8ba1857af7969e9ce34c0041672097bcc6a7250d42a7` | ELF Binary (Linux executable) (ARM 32-bit) | `564f7e8019a6ea70...` | 30/100 | 🟢 LOW | Not in VT |
| `5752ae9a94cebf686664cdbf5cb88f7c53a1cd70947934a0958992bd98b532f4` | Bash Script | `5752ae9a94cebf68...` | 57/100 | 🟡 MEDIUM | **19/75** 🔴 |
| `57f23cc6bcf9cc5955922d4d09c854567897e66d550673ce16cd55ff395f1421` | ELF Binary (Linux executable) (AArch64 64-bit) | `57f23cc6bcf9cc59...` | 30/100 | 🟢 LOW | Not in VT |
| `5850b6e589ea496b093b3c162dab126789ea118276bc3c23ff4cf75c6c19c8d5` | ELF Binary (Linux executable) (unknown (e_machine=0x102) 64-bit) | `5850b6e589ea496b...` | 52/100 | 🟡 MEDIUM | **31/75** 🔴 |
| `586960df8bf559ffbba600f11917a99baed4a875cb7faa5eabc060bcde67277b` | Bash Script | `586960df8bf559ff...` | 76/100 | 🔴 HIGH | **41/75** 🔴 |
| `588390c5d2115707e120fd4286c61216ca80b02f33610669875083edf1671262` | ELF Binary (Linux executable) (ARM 32-bit) | `588390c5d2115707...` | 70/100 | 🔴 HIGH | Not in VT |
| `591e135c571321fed659c2d5a763a4685333e2b1bccd35d19e51a1196878c01f` | ELF Binary (Linux executable) (ARM 32-bit) | `591e135c571321fe...` | 84/100 | 🔴 HIGH | **35/75** 🔴 |
| `59691617d4c9bfe4a9202c318e632faa7c8a2d5dfdb46297e27c1a33971f3530` | ELF Binary (Linux executable) (unknown (e_machine=0x2a) 32-bit) | `59691617d4c9bfe4...` | 54/100 | 🟡 MEDIUM | **37/75** 🔴 |
| `59b756899825573563cd53ae62bcd1f703a765f85797c352964e5246f04a85c0` | ELF Binary (Linux executable) (MIPS 32-bit) | `59b7568998255735...` | 45/100 | 🟡 MEDIUM | **38/74** 🔴 |
| `59da60e031a1bc0cadb4d5b62a9b3047c40c490738b5ca7ed367f4a8440561a3` | Unknown binary | `59da60e031a1bc0c...` | 0/100 | 🟢 LOW | 0/74 ✅ |
| `59efbc56d210575f2f3a4ca620c68650b18911b391f134d0a90a59d212dd7201` | ELF Binary (Linux executable) (x86-64 64-bit) | `59efbc56d210575f...` | 33/100 | 🟢 LOW | **9/75** 🔴 |
| `5a85f6400740f096bfa7a7bf8ad7439a6c44dee83336701daca96b47c3e1472e` | ELF Binary (Linux executable) (ARM 32-bit) | `5a85f6400740f096...` | 70/100 | 🔴 HIGH | Not in VT |
| `5b73969e4df42bd57becfd96fdc5ce13873c48995a19a877bf3030e1399fbf2c` | Shell Script | `5b73969e4df42bd5...` | 71/100 | 🔴 HIGH | **3/75** 🔴 |
| `5b7b9a6449dcf0b779dd72210926d4567453aa40f16b473343a3aa4372798884` | ELF Binary (Linux executable) (AArch64 64-bit) | `5b7b9a6449dcf0b7...` | 42/100 | 🟡 MEDIUM | **32/75** 🔴 |
| `5ea3509f840f6cc8b36e4930c7f6514253c3be358c7f83683c021d51fe6a2b97` | ELF Binary (Linux executable) (x86 32-bit) | `5ea3509f840f6cc8...` | 45/100 | 🟡 MEDIUM | **37/74** 🔴 |
| `5f160094d291b41abe2e65a17c1b1c8a4aec041bf63c72cf01494b2ff37e20c9` | ELF Binary (Linux executable) (ARM 32-bit) | `5f160094d291b41a...` | 65/100 | 🟡 MEDIUM | **39/75** 🔴 |
| `5f5c6ab2eb5b79a9ce1ca4560c7425c9cb6ccb2a37998d9f43217b84247a4c36` | ELF Binary (Linux executable) (x86-64 64-bit) | `5f5c6ab2eb5b79a9...` | 31/100 | 🟢 LOW | **3/75** 🔴 |
| `603dd8562b98ed7e13618d591a2d359f02a3d33b5b8787435aaa0d06f2bf1451` | Unknown binary | `603dd8562b98ed7e...` | 55/100 | 🟡 MEDIUM | **39/76** 🔴 |
| `60bd55de5316f67e270f1e4bccc1254748dff438bc41e473735a9d3f497c5773` | ELF Binary (Linux executable) (AArch64 64-bit) | `60bd55de5316f67e...` | 43/100 | 🟡 MEDIUM | **33/74** 🔴 |
| `60c3986439f423123eeb6e04e04dac447883863fe79dd8b664283cc4d20ec96d` | ELF Binary (Linux executable) (ARM 32-bit) | `60c3986439f42312...` | 86/100 | 🔴 HIGH | **41/75** 🔴 |
| `6137211b79c71309fcfb1688aa91d00b1bbf9f8d0fadd85d7df6fe32632fd4ba` | Bash Script | `6137211b79c71309...` | 61/100 | 🟡 MEDIUM | **29/75** 🔴 |
| `618bba26ac763cce7c9afea749728f9f676a6c4c8fc47faabeb0bb46f72e1c19` | Unknown binary | `618bba26ac763cce...` | 31/100 | 🟢 LOW | **4/75** 🔴 |
| `61aeef0d535d309f4bdda6278a7da4ef9d67674a46b619065b88171ee5c0f581` | Bash Script | `61aeef0d535d309f...` | 76/100 | 🔴 HIGH | **40/75** 🔴 |
| `629db57b96d6e965401d866f895d86c542efe344b3d489630a6ec09d643add76` | ELF Binary (Linux executable) (x86-64 64-bit) | `629db57b96d6e965...` | 45/100 | 🟡 MEDIUM | **38/75** 🔴 |
| `62e3e86a7586174df485af5936639769971cfc62fd9d0f2d5385d5bfa61ea88c` | ELF Binary (Linux executable) (ARM 32-bit) | `62e3e86a7586174d...` | 87/100 | 🔴 HIGH | **44/75** 🔴 |
| `63a93159730be2ed9f0a55773a480911496062ead48fadcb8279d11a35c2810c` | Bash Script | `63a93159730be2ed...` | 50/100 | 🟡 MEDIUM | Not in VT |
| `649bdd8390fae2adabb07e262d6e01892bdd2c36a36ad70f242bd3bae185b856` | ELF Binary (Linux executable) (x86-64 64-bit) | `649bdd8390fae2ad...` | 45/100 | 🟡 MEDIUM | **39/75** 🔴 |
| `64b8416c418c265ee1a7999470d9f688ad8204c1d85341e270e23649ee21e11b` | Python Script | `64b8416c418c265e...` | 67/100 | 🟡 MEDIUM | **19/75** 🔴 |
| `6540251fd7bdea0a972a7704bb603a5b28c201dc69031d410f91fcf2477bb3fd` | Unknown binary | `6540251fd7bdea0a...` | 0/100 | 🟢 LOW | Not in VT |
| `659491543493436ba961770938f1ec59a9fdfde6666950f770ac46c03ca987d7` | ELF Binary (Linux executable) (MIPS 32-bit) | `659491543493436b...` | 57/100 | 🟡 MEDIUM | **43/75** 🔴 |
| `65f241c68881b33c85bff7786a43495627151898e8e36b74f2595aaf1944a438` | ELF Binary (Linux executable) (ARM 32-bit) | `65f241c68881b33c...` | 42/100 | 🟡 MEDIUM | **32/75** 🔴 |
| `6641525ba1231b5af13c06283407a877b7b844af6e52e0075be6bf314d006178` | Unknown binary | `6641525ba1231b5a...` | 0/100 | 🟢 LOW | 0/75 ✅ |
| `67db999e9ab18659c1d595c9112ac9b22065cf05328c156585bda8589d10cb70` | ELF Binary (Linux executable) (x86-64 64-bit) | `67db999e9ab18659...` | 45/100 | 🟡 MEDIUM | **39/74** 🔴 |
| `67e823012241f46e78bf12ced9526ce9719ca21a0a4b3b4f52db62f16e5ec557` | ELF Binary (Linux executable) (ARM 32-bit) | `67e823012241f46e...` | 86/100 | 🔴 HIGH | **41/75** 🔴 |
| `6980031c9f60b74691308715d5fa94fe6265c86d6b2c9b9f41004f41c618dbe8` | ELF Binary (Linux executable) (x86 32-bit) | `6980031c9f60b746...` | 86/100 | 🔴 HIGH | **42/75** 🔴 |
| `698eb8393d55ac1d3e6c2b979a0da5dc297e77a77e656ed198f15d9cb27924b9` | ELF Binary (Linux executable) (x86-64 64-bit) | `698eb8393d55ac1d...` | 42/100 | 🟡 MEDIUM | **31/75** 🔴 |
| `69c3ce17531000fb71b416fd4f1324a057bcee9ac99180f35fecf32b4091fd9b` | ELF Binary (Linux executable) (x86-64 64-bit) | `69c3ce17531000fb...` | 43/100 | 🟡 MEDIUM | **34/75** 🔴 |
| `69d2cc6584f3e273192c863f027dc8d618952a6a40e98fac6533aaa060115ab7` | ELF Binary (Linux executable) (x86-64 64-bit) | `69d2cc6584f3e273...` | 46/100 | 🟡 MEDIUM | **41/75** 🔴 |
| `69e362be9004c4618c047d1d9c2e707b2e3eeea369c43a0f381ceed794845387` | ELF Binary (Linux executable) (MIPS 32-bit) | `69e362be9004c461...` | 30/100 | 🟢 LOW | Not in VT |
| `6a7e1676d52a85906d43a543bdb35f8b3282447a5ce8c98dfad33e04afe79dc6` | Bash Script | `6a7e1676d52a8590...` | 65/100 | 🟡 MEDIUM | **39/75** 🔴 |
| `6aa5054a95d23277df417a5f69cf292e19bc2ef0406bc0c1884935a44e3ce797` | Bash Script | `6aa5054a95d23277...` | 60/100 | 🟡 MEDIUM | **26/75** 🔴 |
| `6aa904125beb01924243b0dd04e0988b16b8bccd5479224f8bbcd762814b303e` | ELF Binary (Linux executable) (unknown (e_machine=0x04) 32-bit) | `6aa904125beb0192...` | 64/100 | 🟡 MEDIUM | **37/75** 🔴 |
| `6aea9105f7c096dd08f3d7920af28709e437ef99aff5b5c5683e490b03f0157d` | ELF Binary (Linux executable) (MIPS 32-bit) | `6aea9105f7c096dd...` | 57/100 | 🟡 MEDIUM | **44/75** 🔴 |
| `6b3a55e0261b0304143f805a24924d0c1c44524821305f31d9277843b8a10f4e` | Unknown binary | `6b3a55e0261b0304...` | 0/100 | 🟢 LOW | 0/75 ✅ |
| `6d1fe6ab3cd04ca5d1ab790339ee2b6577553bc042af3b7587ece0c195267c9b` | Bash Script | `6d1fe6ab3cd04ca5...` | 86/100 | 🔴 HIGH | **40/74** 🔴 |
| `6d2b2f72bc45c6276818298de8b5f24140947c808a89c72fcf63d5e48281ada9` | ELF Binary (Linux executable) (MIPS 32-bit) | `6d2b2f72bc45c627...` | 46/100 | 🟡 MEDIUM | **40/75** 🔴 |
| `6d38d8be9058928878b583202c87b80fe8ff66b347e0d325a3c2b956094bfe7c` | ELF Binary (Linux executable) (MIPS 32-bit) | `6d38d8be90589288...` | 54/100 | 🟡 MEDIUM | **35/75** 🔴 |
| `6db10684e6288b212081f37b01030db2c45d51c0a04995468db6e8b721ecfae9` | Unknown binary | `6db10684e6288b21...` | 0/100 | 🟢 LOW | Not in VT |
| `6ef41d3251793644f01d1a20990882ebf15abfb564a5e4001b4aca76242013dd` | ELF Binary (Linux executable) (x86-64 64-bit) | `6ef41d3251793644...` | 44/100 | 🟡 MEDIUM | **37/75** 🔴 |
| `6f6287e9e363e5457912abb4100053964f28d4d2a0bd3c6046f9035f89022073` | ELF Binary (Linux executable) (ARM 32-bit) | `6f6287e9e363e545...` | 44/100 | 🟡 MEDIUM | **36/75** 🔴 |
| `701536eb0009ae8a05ef4e5de4b38faf55e86556d75e998cff2d4030537228d1` | ELF Binary (Linux executable) (x86-64 64-bit) | `701536eb0009ae8a...` | 39/100 | 🟢 LOW | **23/75** 🔴 |
| `7243738e2b27922cd5daed7bb1e9382e87196583976c7a54372f2f149eec3596` | ELF Binary (Linux executable) (x86 32-bit) | `7243738e2b27922c...` | 46/100 | 🟡 MEDIUM | **40/75** 🔴 |
| `7281ba80ab8d9381405e327ea50e24d9cf2457760a455fa128b9a1b332e3926b` | Bash Script | `7281ba80ab8d9381...` | 44/100 | 🟡 MEDIUM | **12/73** 🔴 |
| `72b4db8a74da275ed7c51ce919e9e8b6d0897c45e50ad8a4bb748a9b681c7ea5` | ELF Binary (Linux executable) (x86-64 64-bit) | `72b4db8a74da275e...` | 41/100 | 🟡 MEDIUM | **29/75** 🔴 |
| `732e796d24da151af2e4ad54d5706248aefe86686f83e5033c7ca8dd19e97954` | ELF Binary (Linux executable) (ARM 32-bit) | `732e796d24da151a...` | 87/100 | 🔴 HIGH | **43/74** 🔴 |
| `73695282607747038a31f516e3f8310a67ae6f2f9e4a0b90b55a40f77272e559` | ELF Binary (Linux executable) (ARM 32-bit) | `7369528260774703...` | 87/100 | 🔴 HIGH | **44/75** 🔴 |
| `74c109e455269524e231ea2448820679b25177f1a70935218ac175d775360cdc` | ELF Binary (Linux executable) (ARM 32-bit) | `74c109e455269524...` | 44/100 | 🟡 MEDIUM | **37/75** 🔴 |
| `75737a0d2987fb60d7a1f17ff2a7122132545e84a327e3a5372be51500a3be12` | ELF Binary (Linux executable) (x86-64 64-bit) | `75737a0d2987fb60...` | 46/100 | 🟡 MEDIUM | **42/75** 🔴 |
| `757a2227b3eccf54c6a904f41a874077c9f2c32d92da9be1ea6385f3011d6ae2` | Bash Script | `757a2227b3eccf54...` | 58/100 | 🟡 MEDIUM | **20/75** 🔴 |
| `765289f938cc2bd64c9778dbabe048afa8ac3277a150c940d2730c14d24687b5` | ELF Binary (Linux executable) (x86-64 64-bit) | `765289f938cc2bd6...` | 46/100 | 🟡 MEDIUM | **40/75** 🔴 |
| `766c1d6bcb81d3e983fb7adbc19c616d7fc01dafb7893738edc242e2adc59c07` | Unknown binary | `766c1d6bcb81d3e9...` | 0/100 | 🟢 LOW | 0/75 ✅ |
| `768fa265ab49cb9a2486a04fd03c5ec31fe98111853387f8efd06396fb34af78` | ELF Binary (Linux executable) (x86-64 64-bit) | `768fa265ab49cb9a...` | 46/100 | 🟡 MEDIUM | **40/75** 🔴 |
| `7720c34f05c646b0c8c69e97d4c9dedb839ee048bc6eee9d064216cbab2649d7` | Unknown binary | `7720c34f05c646b0...` | 0/100 | 🟢 LOW | Not in VT |
| `773dbd8af231023be6f8d9183e5dcafe78a57550b3050eee11b61d73e82a61d9` | Shell Script | `773dbd8af231023b...` | 76/100 | 🔴 HIGH | **15/74** 🔴 |
| `7743d51b055f27435d80785e6a677e4c596be622ccae6f6ebc182499e0a75398` | Unknown binary | `7743d51b055f2743...` | 13/100 | 🟢 LOW | **8/75** 🔴 |
| `7766739193c449206ea63751d23551e2057e4de80f6befaeb7a24eaeb63a5ee1` | ELF Binary (Linux executable) (ARM 32-bit) | `7766739193c44920...` | 86/100 | 🔴 HIGH | **41/75** 🔴 |
| `77ccd5ae0a102102b1c2032ff7f1fa8cc2f1069276f964210e644e1b21d8dd1f` | ELF Binary (Linux executable) (x86-64 64-bit) | `77ccd5ae0a102102...` | 46/100 | 🟡 MEDIUM | **40/75** 🔴 |
| `77ed8c7518a32663fb766f729075dcdddc355c8d6ebe381092df51bb891e0cfc` | ELF Binary (Linux executable) (x86 32-bit) | `77ed8c7518a32663...` | 45/100 | 🟡 MEDIUM | **39/75** 🔴 |
| `783adb7ad6b16fe9818f3e6d48b937c3ca1994ef24e50865282eeedeab7e0d59` | Bash Script | `783adb7ad6b16fe9...` | 60/100 | 🟡 MEDIUM | **26/74** 🔴 |
| `78b37be35efed5a479b8625279049d30b687ad20f090be8e9ec74b773e04544c` | ELF Binary (Linux executable) (ARM 32-bit) | `78b37be35efed5a4...` | 41/100 | 🟡 MEDIUM | **28/75** 🔴 |
| `78b9a466044616187fdde3dd5a3be468a205a17abffab945f528ca583b300563` | ELF Binary (Linux executable) (x86-64 64-bit) | `78b9a46604461618...` | 30/100 | 🟢 LOW | **1/73** 🔴 |
| `7a0df7eb5b8d2de00728b7e21e8841b14ce17df2d53da039f163e7abcb0af8cb` | ELF Binary (Linux executable) (x86-64 64-bit) | `7a0df7eb5b8d2de0...` | 35/100 | 🟢 LOW | **14/75** 🔴 |
| `7a208815a33bd0cdd8c17129108e55bf1a49e8a57846bc53135759bd045bf9e0` | Bash Script | `7a208815a33bd0cd...` | 75/100 | 🔴 HIGH | **38/75** 🔴 |
| `7a4a3a129b726b531941b41d734521e8905d57a57a7e8a0a7e5dff41ed22f6ba` | ELF Binary (Linux executable) (unknown (e_machine=0x5d) 32-bit) | `7a4a3a129b726b53...` | 87/100 | 🔴 HIGH | **43/75** 🔴 |
| `7a9da7d10aa80b0f9e2e3f9e518030c86026a636e0b6de35905e15dd4c8e3e2d` | ELF Binary (Linux executable) (x86-64 64-bit) | `7a9da7d10aa80b0f...` | 46/100 | 🟡 MEDIUM | **40/74** 🔴 |
| `7ad67fcfbf0376a1576cf41c71a816295ba12b3edd33bd3a97ea74efdebeee42` | ELF Binary (Linux executable) (x86-64 64-bit) | `7ad67fcfbf0376a1...` | 30/100 | 🟢 LOW | Not in VT |
| `7b1cbba56bb80e185cdf2097f5716c31d7e0f88f28ad7220b3b5a2cf73859ec8` | Bash Script | `7b1cbba56bb80e18...` | 75/100 | 🔴 HIGH | **38/74** 🔴 |
| `7b5c77e490b373b810ff6039dbd34875618267126ddcddfe3b62b08c7120e298` | Unknown binary | `7b5c77e490b373b8...` | 10/100 | 🟢 LOW | Not in VT |
| `7b61a0032297d2b400d3dd5e69556a8ca31adb717464c247aaf997f4b4de26f6` | Unknown binary | `7b61a0032297d2b4...` | 0/100 | 🟢 LOW | 0/75 ✅ |
| `7c17196772b0ee593ba0ba4ca0745ae229104528393164daa0deb55a1f931182` | Bash Script | `7c17196772b0ee59...` | 57/100 | 🟡 MEDIUM | **19/75** 🔴 |
| `7c4924e260187ddf3efc26e2b305fb1ebd333cd15fdb773f37ff3313da732d36` | ELF Binary (Linux executable) (AArch64 64-bit) | `7c4924e260187ddf...` | 56/100 | 🟡 MEDIUM | **15/75** 🔴 |
| `7da6e84d862ac4605e50d4293100aa6bac4d57b104001937a791c03ec76724b0` | ELF Binary (Linux executable) (x86-64 64-bit) | `7da6e84d862ac460...` | 42/100 | 🟡 MEDIUM | **30/75** 🔴 |
| `7e76874a7c3612f333e1dfb68a9d35c111b5f138df4941f7a6005d6c1ebb83bc` | ELF Binary (Linux executable) (ARM 32-bit) | `7e76874a7c3612f3...` | 70/100 | 🔴 HIGH | Not in VT |
| `7e9b5454e72923f97e7ba34e5b5bba0a7eae2414382e62a17f52e647bf04944c` | Shell Script | `7e9b5454e72923f9...` | 58/100 | 🟡 MEDIUM | **22/75** 🔴 |
| `7eeb49a12710a14273958e8a5c0594987416ce88d46e57f5c28906d9ff892c1d` | ELF Binary (Linux executable) (x86-64 64-bit) | `7eeb49a12710a142...` | 35/100 | 🟢 LOW | **13/74** 🔴 |
| `7fd2bd41e693e49cd09260d85864709cc8066f9681b3c2014d9241f128694915` | Shell Script | `7fd2bd41e693e49c...` | 70/100 | 🔴 HIGH | **25/75** 🔴 |
| `8026e59c5c481b8280404ab39e850bb4f412ae43cdd9cfbc8a1dbaa69302903e` | Unknown binary | `8026e59c5c481b82...` | 42/100 | 🟡 MEDIUM | **32/74** 🔴 |
| `806c1a4193780bbdfdc3db8606747edf12cdc16e8b38e318ed86928c5ce95457` | Python Script | `806c1a4193780bbd...` | 74/100 | 🔴 HIGH | **11/75** 🔴 |
| `80c21e15e56b4a956a48ab5826a9e389a8aeadc8e42fc7713739a4603e14bdf4` | ELF Binary (Linux executable) (x86-64 64-bit) | `80c21e15e56b4a95...` | 45/100 | 🟡 MEDIUM | **38/75** 🔴 |
| `80c3fe2ae1062abf56456f52518bd670f9ec3917b7f85e152b347ac6b6faf880` | Unknown binary | `80c3fe2ae1062abf...` | 0/100 | 🟢 LOW | 0/75 ✅ |
| `80e404f6a1b7c29380ce6a82ed5379e81b3bd50f9ddfde1ab6a849d30959a3d4` | ELF Binary (Linux executable) (unknown (e_machine=0x14) 32-bit) | `80e404f6a1b7c293...` | 52/100 | 🟡 MEDIUM | **32/75** 🔴 |
| `80ef3c6e9929ca834a0a4b5ce2f833689a69e32f3748083e215e24dbc72831f1` | ELF Binary (Linux executable) (ARM 32-bit) | `80ef3c6e9929ca83...` | 86/100 | 🔴 HIGH | **42/75** 🔴 |
| `81146865197d28df5f8a7be46f09f980b2eb305edd633b35764b2543f5763e1f` | Bash Script | `81146865197d28df...` | 56/100 | 🟡 MEDIUM | **15/75** 🔴 |
| `81760addaf68ddd3c15a24e180a2991f6fb4ab330a1650e0a363760cd0c36560` | Shell Script | `81760addaf68ddd3...` | 79/100 | 🔴 HIGH | **24/75** 🔴 |
| `83b1a2347d0feee81edb14b0794589ecb30f527f4de820dd2e2359f47ded2291` | ELF Binary (Linux executable) (ARM 32-bit) | `83b1a2347d0feee8...` | 43/100 | 🟡 MEDIUM | **33/75** 🔴 |
| `844a4dc0d5a523bb37edb535761b978dde5f04b01faa0abbbf7a7dee86261026` | Unknown binary | `844a4dc0d5a523bb...` | 0/100 | 🟢 LOW | Not in VT |
| `84fac1d9c9d83182fa6428365907f7fbeb4c621eb7eb2b2a0140fdcd245b20e9` | ELF Binary (Linux executable) (x86-64 64-bit) | `84fac1d9c9d83182...` | 46/100 | 🟡 MEDIUM | **41/75** 🔴 |
| `85338e737e8b8c9ff9742ebc5bb0b73d91d441774161ad936f14910259d985ba` | ELF Binary (Linux executable) (unknown (e_machine=0x04) 32-bit) | `85338e737e8b8c9f...` | 64/100 | 🟡 MEDIUM | **36/75** 🔴 |
| `85a17fe8e290a224a717445d0f5e819283567101a92945ea10069946dc7e19d8` | Shell Script | `85a17fe8e290a224...` | 62/100 | 🟡 MEDIUM | **31/75** 🔴 |
| `8600929ff019567828202164c6cd62b08223badc1f6dc7216e3e5dcc5501b3c1` | ELF Binary (Linux executable) (ARM 32-bit) | `8600929ff0195678...` | 41/100 | 🟡 MEDIUM | **29/75** 🔴 |
| `863225e8f04a5c54ce5e0581241c8c748a838b7962a811b5ffa5d4eea4370d13` | ELF Binary (Linux executable) (MIPS 32-bit) | `863225e8f04a5c54...` | 44/100 | 🟡 MEDIUM | **36/75** 🔴 |
| `86d8009adfe4e9af331a946e5a750999fd1a5c73be2ac4f5453b731a3ec75932` | Bash Script | `86d8009adfe4e9af...` | 63/100 | 🟡 MEDIUM | **33/74** 🔴 |
| `86ff9f8a929bf4a61c46da2e2cde2de2cb71f1d6429134c52fad7b82b46e847e` | ELF Binary (Linux executable) (AArch64 64-bit) | `86ff9f8a929bf4a6...` | 30/100 | 🟢 LOW | Not in VT |
| `87a4e8e1c1056ee839eeb03f5108c87ea9bc4b9bce220ab5002f2853b26044b6` | ELF Binary (Linux executable) (ARM 32-bit) | `87a4e8e1c1056ee8...` | 59/100 | 🟡 MEDIUM | **24/75** 🔴 |
| `880d44bc4310c80017e14e1ffed543132168d7ec4bd2c8d9a76c82a9ac5368aa` | ELF Binary (Linux executable) (x86-64 64-bit) | `880d44bc4310c800...` | 45/100 | 🟡 MEDIUM | **39/75** 🔴 |
| `883fcd561a036e47df05454c20c81160ed36df70478af2dc6f0789e98b4a7b54` | ELF Binary (Linux executable) (x86 32-bit) | `883fcd561a036e47...` | 40/100 | 🟡 MEDIUM | **26/74** 🔴 |
| `885eedb41d5008249366afbedb69879cb793555ed0594b9bfa7f61f0cecfb0c6` | ELF Binary (Linux executable) (ARM 32-bit) | `885eedb41d500824...` | 75/100 | 🔴 HIGH | **37/74** 🔴 |
| `889f8101436dbf4c3d7bf4a8ed9c399bbacedaaf0c64c731eeebcd2cee6f435b` | Bash Script | `889f8101436dbf4c...` | 66/100 | 🟡 MEDIUM | **16/75** 🔴 |
| `88d028a54a136782982817d1d93c89b075b7f04897b0c0681311add7c8712eb6` | ELF Binary (Linux executable) (x86-64 64-bit) | `88d028a54a136782...` | 87/100 | 🔴 HIGH | **44/74** 🔴 |
| `8972c09e4cdb63326e05b97d1275591d1eda33ebe9ab4af9717492c751912bf5` | Bash Script | `8972c09e4cdb6332...` | 60/100 | 🟡 MEDIUM | **25/75** 🔴 |
| `8bb7c5f5bbdf9d1738a2304d6741ea3613737c563dd5b876e6a89942fa469e10` | ELF Binary (Linux executable) (x86-64 64-bit) | `8bb7c5f5bbdf9d17...` | 44/100 | 🟡 MEDIUM | **37/75** 🔴 |
| `8c0da2c903eaf8aeeaef90db5ff708313ff807673da59e70edf2a2569d77b332` | ELF Binary (Linux executable) (MIPS 32-bit) | `8c0da2c903eaf8ae...` | 44/100 | 🟡 MEDIUM | **36/74** 🔴 |
| `8df2346597e0e753d3256cdf100f846664706ce81942531aab44e39a80dd2077` | ELF Binary (Linux executable) (ARM 32-bit) | `8df2346597e0e753...` | 58/100 | 🟡 MEDIUM | **21/75** 🔴 |
| `8e1a67a5c03b3cd818f046c7a1605afccc0ee5ce437a0d099881f1872b54bc70` | ELF Binary (Linux executable) (x86 32-bit) | `8e1a67a5c03b3cd8...` | 45/100 | 🟡 MEDIUM | **39/75** 🔴 |
| `8e5214c220d8b78bb694ec350dbcabaeba5b1597df13805570ff1b6ba17610c1` | ELF Binary (Linux executable) (x86-64 64-bit) | `8e5214c220d8b78b...` | 45/100 | 🟡 MEDIUM | **38/73** 🔴 |
| `8e7395ed4110a27c717f63cd7e039b19939c87c9283710108ebc38946f4fbf98` | Shell Script | `8e7395ed4110a27c...` | 62/100 | 🟡 MEDIUM | **6/75** 🔴 |
| `8ebb41b0bfd24c9f2525723c51b6612aade42f84591e2323417636886774d49a` | ELF Binary (Linux executable) (MIPS 32-bit) | `8ebb41b0bfd24c9f...` | 45/100 | 🟡 MEDIUM | **38/75** 🔴 |
| `8ec920a35a7c6dd60e4aeb3b1ed09cd344f4c5191d4314a05ce72bf757377c86` | ELF Binary (Linux executable) (AArch64 64-bit) | `8ec920a35a7c6dd6...` | 42/100 | 🟡 MEDIUM | **32/74** 🔴 |
| `8ee57538c54d91114aaf824330878c6bca5e905f32a7d4ee7517e1efd364e19c` | Unknown binary | `8ee57538c54d9111...` | 56/100 | 🟡 MEDIUM | **40/74** 🔴 |
| `8f96d5a5cd41a687f19e53ba7d9f2dc649227b9d27af957e55c480ea22cb30a3` | Shell Script | `8f96d5a5cd41a687...` | 74/100 | 🔴 HIGH | **10/74** 🔴 |
| `8ff4ec9fecd2414e0e82ca2807ee983d11ba67a85b4ffe2fa0ac1cbe0679d5fb` | Unknown binary | `8ff4ec9fecd2414e...` | 0/100 | 🟢 LOW | Not in VT |
| `9066ac0e2cc708b8cf5ced8e5b7d9d754f848c5769521a2db252bf518616ef33` | ELF Binary (Linux executable) (x86-64 64-bit) | `9066ac0e2cc708b8...` | 40/100 | 🟡 MEDIUM | **26/74** 🔴 |
| `929701008125359f5a4560283c720355cf987868005f48fa8a3df85de1e905f8` | ELF Binary (Linux executable) (x86-64 64-bit) | `929701008125359f...` | 45/100 | 🟡 MEDIUM | **39/75** 🔴 |
| `938d5d3054da170715410084aef8fc7d029a4adf6e622b4245619ec0cc3bddf2` | ELF Binary (Linux executable) (MIPS 32-bit) | `938d5d3054da1707...` | 52/100 | 🟡 MEDIUM | **30/75** 🔴 |
| `93e71b122a432c2b7acf6a5db6ee3e42e792ef240acee466c4310b052e2416db` | Shell Script | `93e71b122a432c2b...` | 62/100 | 🟡 MEDIUM | **31/73** 🔴 |
| `941efe52eb858311653bf2c1e855555cf735896d500f11ea90aaf7e93d1faa3f` | ELF Binary (Linux executable) (ARM 32-bit) | `941efe52eb858311...` | 87/100 | 🔴 HIGH | **44/75** 🔴 |
| `945afece38f108d7c1c5c71e785fbf452f7de803ca1f207e6eae1f9dd3d5ae80` | ELF Binary (Linux executable) (ARM 32-bit) | `945afece38f108d7...` | 86/100 | 🔴 HIGH | **39/73** 🔴 |
| `948252b47f283f37068e4df704dc3b426a6f4ca2f9d489785a5b4c219e89bfc3` | ELF Binary (Linux executable) (ARM 32-bit) | `948252b47f283f37...` | 38/100 | 🟢 LOW | **22/75** 🔴 |
| `9646ec7df450cf35e898623f8eb1dd3fe66569730156d0bb055d04ebb5272afc` | Unknown binary | `9646ec7df450cf35...` | 55/100 | 🟡 MEDIUM | **40/76** 🔴 |
| `97268f6b6a4daa31ec849f6535545badda10045bd584c3c14c885ec1e504af17` | Bash Script | `97268f6b6a4daa31...` | 55/100 | 🟡 MEDIUM | **13/75** 🔴 |
| `97a1e6f817d44a4f8b07fdebaf9357786742096c470eb5d78e789b6bb53979bb` | ELF Binary (Linux executable) (x86-64 64-bit) | `97a1e6f817d44a4f...` | 43/100 | 🟡 MEDIUM | **34/74** 🔴 |
| `97bd637e85a43b1dcf4a98b4a5d7fe041050ef56521f3a1944432092832a7e1d` | Bash Script | `97bd637e85a43b1d...` | 60/100 | 🟡 MEDIUM | Not in VT |
| `97e5f3961aa9b4b9915df76d888f6ffee14b520871f1cc9ee1be21aed99b8d29` | ELF Binary (Linux executable) (ARM 32-bit) | `97e5f3961aa9b4b9...` | 64/100 | 🟡 MEDIUM | **35/75** 🔴 |
| `980b0ae99d84941d6765e14ad1c353069d13e3b0c26aba82ee3db08c6885cb43` | Unknown binary | `980b0ae99d84941d...` | 32/100 | 🟢 LOW | **7/75** 🔴 |
| `98792483aed3a9e0105cdaca1d5208916c07c45e0c46229e221a753fe3db0d30` | ELF Binary (Linux executable) (ARM 32-bit) | `98792483aed3a9e0...` | 86/100 | 🔴 HIGH | **40/75** 🔴 |
| `99eb3db242fe9195e0d63f93ea0d498454841620b556a5f4d7a3aaa336842520` | ELF Binary (Linux executable) (x86-64 64-bit) | `99eb3db242fe9195...` | 44/100 | 🟡 MEDIUM | **37/75** 🔴 |
| `9a64950f2bb05730b62ce2be6324e9be31efee78b581bdcb609249a9077b75cd` | ELF Binary (Linux executable) (MIPS 32-bit) | `9a64950f2bb05730...` | 43/100 | 🟡 MEDIUM | **33/75** 🔴 |
| `9b3fde5cad3037c0ed14a74c1d9b339081b7eb53dbcb2057573834a9d37a4db3` | ELF Binary (Linux executable) (x86-64 64-bit) | `9b3fde5cad3037c0...` | 47/100 | 🟡 MEDIUM | **43/75** 🔴 |
| `9c1706f25c502852bbc7b7bb9477392e17d9e7f6e33c9aec3a8a7ffa04a74a6c` | ELF Binary (Linux executable) (x86-64 64-bit) | `9c1706f25c502852...` | 42/100 | 🟡 MEDIUM | **30/75** 🔴 |
| `9c67e4693e9c4cbcc2daadb3a09722977c4b5f90c31c7a5815d8be4ba371dc3f` | ELF Binary (Linux executable) (ARM 32-bit) | `9c67e4693e9c4cbc...` | 84/100 | 🔴 HIGH | **36/75** 🔴 |
| `9cbbeb3f16791eb75f9dd1311268e2d6f584d442320b1ff453c5e12903b30f7b` | Unknown binary | `9cbbeb3f16791eb7...` | 55/100 | 🟡 MEDIUM | **38/75** 🔴 |
| `9e20a89656ded0ac98037e9eaa7caffa1d8f2457b8edd26d005d9f8d138b405a` | Shell Script | `9e20a89656ded0ac...` | 50/100 | 🟡 MEDIUM | **1/73** 🔴 |
| `9e2e7f57fa1f117b911b741e29fde7a53c047ed34ceb3ccef354db2bb4c38017` | ELF Binary (Linux executable) (MIPS 32-bit) | `9e2e7f57fa1f117b...` | 43/100 | 🟡 MEDIUM | **33/75** 🔴 |
| `9e5b93d3095f577136717e6aae8b51fea50d66ef9123eedccfc23b8faebf6d6c` | ELF Binary (Linux executable) (x86-64 64-bit) | `9e5b93d3095f5771...` | 44/100 | 🟡 MEDIUM | **35/74** 🔴 |
| `9f50ff1eb3f4d67a685791f56e38a9ec1d7368b1f16e42b603857672a3f448cf` | ELF Binary (Linux executable) (x86-64 64-bit) | `9f50ff1eb3f4d67a...` | 47/100 | 🟡 MEDIUM | **43/74** 🔴 |
| `9f8d432eeedead73a1cd05de35b67816391585df5db0a1494d1806b56552edca` | Unknown binary | `9f8d432eeedead73...` | 0/100 | 🟢 LOW | Not in VT |
| `a0deb39daf7dc464683eff03f1229aeefb952538ddfeb8101052d27caa6b27a8` | Unknown binary | `a0deb39daf7dc464...` | 0/100 | 🟢 LOW | Not in VT |
| `a151d3f4f2422531f30a843ffb35479596c86722bb103bdf8591105687f9b125` | ELF Binary (Linux executable) (x86-64 64-bit) | `a151d3f4f2422531...` | 44/100 | 🟡 MEDIUM | **36/75** 🔴 |
| `a19db3d3c0a66608e9ab3652aaf2cfde36328111f9b3423d999e2ecdbc9e0ffe` | Unknown binary | `a19db3d3c0a66608...` | 0/100 | 🟢 LOW | 0/74 ✅ |
| `a270f2f820b4174364705ae20819cc94e6d6537562eb0e6c0e5b81bbd9a3e456` | Unknown binary | `a270f2f820b41743...` | 0/100 | 🟢 LOW | 0/74 ✅ |
| `a2e4bffad60c28b5b7014035c42a4af7d3186fc0ce19fba0695d506ee2787796` | Bash Script | `a2e4bffad60c28b5...` | 70/100 | 🔴 HIGH | Not in VT |
| `a2f3d6d2bd82a65939f4e939bce242e8e246014fb3a9a9d5c3769ed7dcfffe24` | Unknown binary | `a2f3d6d2bd82a659...` | 0/100 | 🟢 LOW | 0/74 ✅ |
| `a485511f190cca50a45098bddd4f45f7bdeb8467f12cf726d1659fa3326aa5be` | ELF Binary (Linux executable) (x86 32-bit) | `a485511f190cca50...` | 44/100 | 🟡 MEDIUM | **35/75** 🔴 |
| `a48c84f1ce12eecb900ffee1e4c62338986eb771c873e58799fb4b3c3be7e26c` | ELF Binary (Linux executable) (x86 32-bit) | `a48c84f1ce12eecb...` | 86/100 | 🔴 HIGH | **40/75** 🔴 |
| `a509a971533ed05fff3536583fb6e39d24e98472aafa2c06da0eea6df6617e07` | Shell Script | `a509a971533ed05f...` | 60/100 | 🟡 MEDIUM | **25/73** 🔴 |
| `a531f3e6224862abd00091c4955d535ace2bb886df53bdcd59c3a32b44c93629` | ELF Binary (Linux executable) (x86-64 64-bit) | `a531f3e6224862ab...` | 44/100 | 🟡 MEDIUM | **35/75** 🔴 |
| `a62694b9dd36c5e9ebf016125df88a879c248383775584d67471dc3bd93fa68f` | ELF Binary (Linux executable) (ARM 32-bit) | `a62694b9dd36c5e9...` | 42/100 | 🟡 MEDIUM | **32/75** 🔴 |
| `a68a4a508a26b77c50c15243812abfc34188cb2c2459fd97d8f0ff80277dbd02` | ELF Binary (Linux executable) (ARM 32-bit) | `a68a4a508a26b77c...` | 70/100 | 🔴 HIGH | Not in VT |
| `a6ea67372e5b31bfd633d9745541577e9f3edb39f0eea75cf9679b632ca04908` | ELF Binary (Linux executable) (unknown (e_machine=0x04) 32-bit) | `a6ea67372e5b31bf...` | 53/100 | 🟡 MEDIUM | **34/75** 🔴 |
| `a6fbbdec757b0fe91ea18dc3d9f7b379c18ca49eeef63afaea8da3c9385b1049` | ELF Binary (Linux executable) (x86-64 64-bit) | `a6fbbdec757b0fe9...` | 46/100 | 🟡 MEDIUM | **40/74** 🔴 |
| `a7736dcdbdcfb5fe804d00c2d11dcb7b1ecf31b9d8da65941e1a8c0c7bd64f4e` | ELF Binary (Linux executable) (MIPS 32-bit) | `a7736dcdbdcfb5fe...` | 43/100 | 🟡 MEDIUM | **32/72** 🔴 |
| `a8460f446be540410004b1a8db4083773fa46f7fe76fa84219c93daa1669f8f2` | Unknown binary | `a8460f446be54041...` | 12/100 | 🟢 LOW | **32/75** 🔴 |
| `a852f8958a507f7823fed1a0610df893b90758affeee2196fb9bddadbac06344` | ELF Binary (Linux executable) (x86-64 64-bit) | `a852f8958a507f78...` | 45/100 | 🟡 MEDIUM | **39/75** 🔴 |
| `a85f91fefbe5bd7554306390160a8e55c02f502ab4ce88bb347fe17992d16f65` | Bash Script | `a85f91fefbe5bd75...` | 60/100 | 🟡 MEDIUM | **27/75** 🔴 |
| `a8fbb5195a6e792c94f0945e11e3b4e07485f1f80cf3a87fad81dd6718ce609b` | ELF Binary (Linux executable) (x86-64 64-bit) | `a8fbb5195a6e792c...` | 44/100 | 🟡 MEDIUM | **37/75** 🔴 |
| `a9a88341ffe047b961e0ee3f2a50b4b1322dcae176aa690fadfcd24c7c67cb52` | Bash Script | `a9a88341ffe047b9...` | 70/100 | 🔴 HIGH | Not in VT |
| `a9b88512ba552d7c5f283e2e1e070428b0f99db8c4c3b761a51aa2cb0af81015` | ELF Binary (Linux executable) (ARM 32-bit) | `a9b88512ba552d7c...` | 85/100 | 🔴 HIGH | **38/75** 🔴 |
| `aa23c2caeb41f7612e871b0179b9191caa2e5fde2c963216dc6abdd02d826d42` | Shell Script | `aa23c2caeb41f761...` | 53/100 | 🟡 MEDIUM | **9/72** 🔴 |
| `aa62e819aa0dac63aea2317a4c038cd88eefe2bc8502de24f56ab22262b29fe9` | Unknown binary | `aa62e819aa0dac63...` | 0/100 | 🟢 LOW | Not in VT |
| `aa92fb3015e189bd59372a0fb43708d6127f936e7a4ede2c424d906023e0cfbe` | ELF Binary (Linux executable) (ARM 32-bit) | `aa92fb3015e189bd...` | 86/100 | 🔴 HIGH | **42/75** 🔴 |
| `ab1aa8beaecaf9d5f4f03122bd0f63801f02c8f4d3d2b69d5996bcc9268a0bbf` | Unknown binary | `ab1aa8beaecaf9d5...` | 20/100 | 🟢 LOW | Not in VT |
| `ab5ea6651fa00f33f10de1069c377904acf6d99cc0fabe349b31eeba491f836b` | ELF Binary (Linux executable) (x86 32-bit) | `ab5ea6651fa00f33...` | 45/100 | 🟡 MEDIUM | **38/74** 🔴 |
| `ad19b70c4e523ef24baf5e062d2200e139b619b56049219d41cd0397faff2c40` | Shell Script | `ad19b70c4e523ef2...` | 61/100 | 🟡 MEDIUM | **28/75** 🔴 |
| `ad2c2ec738ac3b8e517ccc21b33167316434fb0cb27af247d4087a30820aa66a` | ELF Binary (Linux executable) (x86-64 64-bit) | `ad2c2ec738ac3b8e...` | 40/100 | 🟡 MEDIUM | **26/74** 🔴 |
| `ad46b84535afa896a979ddb95ed5437186525e385abb739c4a259260e502221e` | Shell Script | `ad46b84535afa896...` | 67/100 | 🟡 MEDIUM | **19/73** 🔴 |
| `ae8d459595257f2f22c9d1ff74c4fb8a91643fad7899b57556496716692b904e` | Unknown binary | `ae8d459595257f2f...` | 0/100 | 🟢 LOW | 0/74 ✅ |
| `af062bc5584636c98907b1c0b8e8e8632b860b9af789c023284f797303dc7e0c` | ELF Binary (Linux executable) (MIPS 32-bit) | `af062bc5584636c9...` | 45/100 | 🟡 MEDIUM | **37/74** 🔴 |
| `b0215599b23e675722bc4fa164ddd1ae79d25fe38d3af14852798183425e8d30` | ELF Binary (Linux executable) (ARM 32-bit) | `b0215599b23e6757...` | 70/100 | 🔴 HIGH | Not in VT |
| `b0a92514df516b4d386bf55b419c620225d4c5e020ea93fc48183fa72b226ba8` | ELF Binary (Linux executable) (MIPS 32-bit) | `b0a92514df516b4d...` | 42/100 | 🟡 MEDIUM | **31/72** 🔴 |
| `b0cb295ee53ada54d9c76ceb66b2359dda58fd484f0155fab87f0e8813fffc1c` | Bash Script | `b0cb295ee53ada54...` | 61/100 | 🟡 MEDIUM | **29/75** 🔴 |
| `b1382d28cde143d28367944962e5b5fc01161663e6c34913ffb1d48e9242f1f1` | ELF Binary (Linux executable) (AArch64 64-bit) | `b1382d28cde143d2...` | 30/100 | 🟢 LOW | Not in VT |
| `b1633346a694467b99d9596fe36d0cc88ff1f82f8e86f1c53d3218de1839a43e` | Python Script | `b1633346a694467b...` | 70/100 | 🔴 HIGH | **26/75** 🔴 |
| `b16e15764b8bc06c5c3f9f19bc8b99fa48e7894aa5a6ccdad65da49bbf564793` | Unknown binary | `b16e15764b8bc06c...` | 0/100 | 🟢 LOW | 0/75 ✅ |
| `b18ef28c6c0ab3b74f2eb936fe611ecab8ac0527d0ce9da11eb029c69eb4b32a` | ELF Binary (Linux executable) (x86-64 64-bit) | `b18ef28c6c0ab3b7...` | 86/100 | 🔴 HIGH | **40/74** 🔴 |
| `b1b8308d882329d9d10fed76e51cbdcba10a899abeeda81cda4764f61a4804d1` | Unknown binary | `b1b8308d882329d9...` | 56/100 | 🟡 MEDIUM | **39/73** 🔴 |
| `b1e4374da060cb4bf9ff872f3e060486d9cd400519e0b2823f61670d64148ab4` | ELF Binary (Linux executable) (x86-64 64-bit) | `b1e4374da060cb4b...` | 45/100 | 🟡 MEDIUM | **38/74** 🔴 |
| `b20f39fc00d242e706b6c30367ad811c676e0575050a4ec2f30104b696944b49` | ELF Binary (Linux executable) (x86-64 64-bit) | `b20f39fc00d242e7...` | 40/100 | 🟡 MEDIUM | **26/74** 🔴 |
| `b25c3c740aead577c7c89894e80ee57c63d5acd78e62d789213fda023bfbaf3c` | Bash Script | `b25c3c740aead577...` | 74/100 | 🔴 HIGH | **36/75** 🔴 |
| `b27ef08567ef869766b94747011a57bd187040fc114927b4b22d29a894bd03a1` | Bash Script | `b27ef08567ef8697...` | 57/100 | 🟡 MEDIUM | **19/73** 🔴 |
| `b2e7ae5008d7e9f244ee9ac5fa9f276a8920fac0d968c40129a552e576ec8855` | Unknown binary | `b2e7ae5008d7e9f2...` | 0/100 | 🟢 LOW | 0/75 ✅ |
| `b5147693ed4a8744cd3c32e2a2b8c6ec77acc6c8f0494b994398161a0ba009c5` | Shell Script | `b5147693ed4a8744...` | 42/100 | 🟡 MEDIUM | **5/75** 🔴 |
| `b554626d55b7f6104c10217c4f3d61dec4228e803cf9ac4aa4051d6df681ce37` | Unknown binary | `b554626d55b7f610...` | 0/100 | 🟢 LOW | 0/75 ✅ |
| `b593c1e45032da3554fa90659ee6ff0d816ce9cb2e5c59b83f3394bad845e31d` | ELF Binary (Linux executable) (AArch64 64-bit) | `b593c1e45032da35...` | 30/100 | 🟢 LOW | Not in VT |
| `b5eec555aa0e07b1af33a0ec195a3fb195e1543339d22305fffbfa7e6a7b4381` | Bash Script | `b5eec555aa0e07b1...` | 65/100 | 🟡 MEDIUM | **39/75** 🔴 |
| `b65b8dd173d10c56ee2193b6cda16d4ad0912de28ed98cf36d46023fcc78a793` | ELF Binary (Linux executable) (x86-64 64-bit) | `b65b8dd173d10c56...` | 44/100 | 🟡 MEDIUM | **35/75** 🔴 |
| `b694d9c69417fe8514f2ab80e7f73af18e0653ca774e4eb14c74a3775d69cc4a` | Bash Script | `b694d9c69417fe85...` | 75/100 | 🔴 HIGH | **38/75** 🔴 |
| `b6aa0f132c4e9f1456464d8a3fd55a309ed984077e020de89f4d9a8ffca84613` | Bash Script | `b6aa0f132c4e9f14...` | 63/100 | 🟡 MEDIUM | **33/75** 🔴 |
| `b6abe7085fc26a157f98d78061026d2c7c9f7a887613b85e55788fbb5cfa6922` | Bash Script | `b6abe7085fc26a15...` | 75/100 | 🔴 HIGH | **38/73** 🔴 |
| `b6be464cfa1aa3da36b87ef66352befa6a393c097d70deb68a19fe65fdb7955b` | Unknown binary | `b6be464cfa1aa3da...` | 0/100 | 🟢 LOW | Not in VT |
| `b7a91c8f10e64ce50ed08bacb03930d1e21af876463f005ec4b11f3ed5f59adf` | ELF Binary (Linux executable) (MIPS 32-bit) | `b7a91c8f10e64ce5...` | 59/100 | 🟡 MEDIUM | **48/75** 🔴 |
| `b92cccfed2e943993a36c44049ede7070d7bf0431b1907a48e8b2339422ea45c` | ELF Binary (Linux executable) (x86 32-bit) | `b92cccfed2e94399...` | 30/100 | 🟢 LOW | Not in VT |
| `b992e0488abed5c19f215626dee38cc4b7b92b918ab194e276924a462aa97c3f` | ELF Binary (Linux executable) (ARM 32-bit) | `b992e0488abed5c1...` | 86/100 | 🔴 HIGH | **41/75** 🔴 |
| `b9d85a21d9e441391c15def25d1fafec8835463053407b33f6e2fba8f7c7d507` | Shell Script | `b9d85a21d9e44139...` | 30/100 | 🟢 LOW | Not in VT |
| `b9e7aa99fbaecf230300030d7fb27cd36114cc20b8d1b3a86306b89961314828` | Unknown binary | `b9e7aa99fbaecf23...` | 0/100 | 🟢 LOW | 0/74 ✅ |
| `ba94350c0df51ffebfc75e2a721c46b6cbe63ae94450ba8e3cc58a319ed3f17b` | ELF Binary (Linux executable) (MIPS 32-bit) | `ba94350c0df51ffe...` | 41/100 | 🟡 MEDIUM | **28/75** 🔴 |
| `ba9ca1f7995ad2647cab12e384331ceef0047331623371a974b88c4d51cda627` | Bash Script | `ba9ca1f7995ad264...` | 58/100 | 🟡 MEDIUM | **20/75** 🔴 |
| `baf25a0c5669269aaa9ce31a1e827e7ef3870691538542a4ed21ff5f746aea11` | ELF Binary (Linux executable) (x86-64 64-bit) | `baf25a0c5669269a...` | 47/100 | 🟡 MEDIUM | **42/74** 🔴 |
| `bc917f6bbce0845d39c27ee8147a140bf5ab594f50558024f0ec925864ec69c7` | ELF Binary (Linux executable) (MIPS 32-bit) | `bc917f6bbce0845d...` | 30/100 | 🟢 LOW | Not in VT |
| `bcc130d7635ef1ef7350d3135bf3e4abb606dce75f1972636144f96b12839425` | Bash Script | `bcc130d7635ef1ef...` | 73/100 | 🔴 HIGH | **33/74** 🔴 |
| `bcfbd1d0c98844ddd4795a6df4e6431a494a0320c72413f188b50140cd30f506` | ELF Binary (Linux executable) (ARM 32-bit) | `bcfbd1d0c98844dd...` | 87/100 | 🔴 HIGH | **43/75** 🔴 |
| `bd065fb5504cd702dba8d6216d836617021e25be3002dc0bc8db43402ba7af55` | ELF Binary (Linux executable) (MIPS 32-bit) | `bd065fb5504cd702...` | 86/100 | 🔴 HIGH | **41/75** 🔴 |
| `bd0de49bbbe6144e75577270eb49d84b7e504fd213cf79ca067c18274248b893` | Shell Script | `bd0de49bbbe6144e...` | 73/100 | 🔴 HIGH | **8/74** 🔴 |
| `bdd90b74a6d1811e7c92ef1b48c5e5c7f8f3fc1164393402f9ad5f6ede7df40c` | ELF Binary (Linux executable) (x86-64 64-bit) | `bdd90b74a6d1811e...` | 30/100 | 🟢 LOW | 0/73 ✅ |
| `be22794d92d557c69a9b8cb7436b8faf028d662d3f096e7f64ad3534059af6dc` | Bash Script | `be22794d92d557c6...` | 58/100 | 🟡 MEDIUM | **20/75** 🔴 |
| `be24e3ff143568fc82e42ed4aeee92e3f6f58c5fe3c5bb442cf4b998c90463d2` | ELF Binary (Linux executable) (AArch64 64-bit) | `be24e3ff143568fc...` | 44/100 | 🟡 MEDIUM | **37/75** 🔴 |
| `be6ff334e001d7ddd14ef3b3d4c86bbafe8f06177a68f3db96488e46f83ee89a` | Unknown binary | `be6ff334e001d7dd...` | 0/100 | 🟢 LOW | Not in VT |
| `bf8b6b4846ad542696304b6d7e339d2c1425cd27aa61ac48df08c1de2dc4fabb` | ELF Binary (Linux executable) (x86-64 64-bit) | `bf8b6b4846ad5426...` | 45/100 | 🟡 MEDIUM | **38/75** 🔴 |
| `bfb4fc546e7c80572a85cea5828f27621dcefb05a35c06685e43cc67f8d3a48b` | ELF Binary (Linux executable) (ARM 32-bit) | `bfb4fc546e7c8057...` | 45/100 | 🟡 MEDIUM | **38/75** 🔴 |
| `c0523063abe84c4064e3fad4f5503f9a7ea500420ddf909ef4ae1979da45cc15` | Shell Script | `c0523063abe84c40...` | 81/100 | 🔴 HIGH | **28/75** 🔴 |
| `c14491979811b95f025be5274feb90ff296bcd4438c99f9121c8a5a7de8c4274` | ELF Binary (Linux executable) (ARM 32-bit) | `c14491979811b95f...` | 56/100 | 🟡 MEDIUM | **41/75** 🔴 |
| `c2069884a795c4bea4565f69acde008d23473d9b9b80fd76ca125a042d4cbe73` | ELF Binary (Linux executable) (AArch64 64-bit) | `c2069884a795c4be...` | 62/100 | 🟡 MEDIUM | **32/75** 🔴 |
| `c2d46e3684e14b18accac3fe1f55f5532b31474e428de4ee5089c87a11e7b1d1` | Unknown binary | `c2d46e3684e14b18...` | 0/100 | 🟢 LOW | Not in VT |
| `c4267b376a0d4b9153ea0d44d5986cd469bd36beb3fd16dfe79c12148c54b5d1` | ELF Binary (Linux executable) (x86-64 64-bit) | `c4267b376a0d4b91...` | 40/100 | 🟡 MEDIUM | **27/75** 🔴 |
| `c4831b6b3b219be7509b32be2375a05c8e8be61aaf98177d9e6e2ea45d66c0fd` | Unknown binary | `c4831b6b3b219be7...` | 0/100 | 🟢 LOW | Not in VT |
| `c68b566863960c84300388c0d900581b4b20fcc724ba9ad594b5b345ede13027` | ELF Binary (Linux executable) (ARM 32-bit) | `c68b566863960c84...` | 40/100 | 🟡 MEDIUM | **26/75** 🔴 |
| `c690e62656d6dc1994d4130e52c952dcc93230df773f4f5e4c5df28e019fbfc7` | Unknown binary | `c690e62656d6dc19...` | 0/100 | 🟢 LOW | 0/73 ✅ |
| `c7cf5a8802506852d057798cfcd862f89af5a48f3239fbb3e905f112987f0cd6` | ELF Binary (Linux executable) (ARM 32-bit) | `c7cf5a8802506852...` | 45/100 | 🟡 MEDIUM | **37/73** 🔴 |
| `c8545034cd4fe71eeadb24dacddc5da95c4311c7112c299f1325801f3e06f928` | ELF Binary (Linux executable) (x86 32-bit) | `c8545034cd4fe71e...` | 85/100 | 🔴 HIGH | **39/74** 🔴 |
| `c86da460d1d2ff18647ad8d99d08b029e69764f253a635f565d42c3f00555ee4` | ELF Binary (Linux executable) (ARM 32-bit) | `c86da460d1d2ff18...` | 85/100 | 🔴 HIGH | **39/75** 🔴 |
| `c9f53c5a7971ce9053edf75583484635154ad09b791cfde914775d49045b1328` | ELF Binary (Linux executable) (x86-64 64-bit) | `c9f53c5a7971ce90...` | 45/100 | 🟡 MEDIUM | **38/74** 🔴 |
| `cb0a5ec62de0f5ff9ce345842fffea94d6fce3fa763513850f96a226df337d66` | Unknown binary | `cb0a5ec62de0f5ff...` | 10/100 | 🟢 LOW | Not in VT |
| `cb199f6560445b0ce5d20c34e06c5d04a4f56838c693b7c8d27476ee8855e35b` | Unknown binary | `cb199f6560445b0c...` | 0/100 | 🟢 LOW | 0/74 ✅ |
| `cb1c3496202d7eb1803dc24fbecc332a245b52878084c1af23c2cca3ea52de09` | ELF Binary (Linux executable) (ARM 32-bit) | `cb1c3496202d7eb1...` | 85/100 | 🔴 HIGH | **39/75** 🔴 |
| `cc87390d87be2b8377ffe32df42d30c56b46c0293ae7a126f466140ad2c2577f` | ELF Binary (Linux executable) (ARM 32-bit) | `cc87390d87be2b83...` | 84/100 | 🔴 HIGH | **36/75** 🔴 |
| `ccb54c893ebd9a3818b1278f1a8863b6efbb7d637a7774a4a1f45d9c798ff4f7` | ELF Binary (Linux executable) (x86-64 64-bit) | `ccb54c893ebd9a38...` | 31/100 | 🟢 LOW | **3/75** 🔴 |
| `ccdb70fd06c1c87dfcdfb05f5579bd6df127662a3e8a9cf0ceb2658701618c8b` | Bash Script | `ccdb70fd06c1c87d...` | 57/100 | 🟡 MEDIUM | **19/75** 🔴 |
| `cd6dc7a2725ad8550e21cc16f471519e3e2abd32df2acb45804d5af6a078c44f` | ELF Binary (Linux executable) (RISC-V 64-bit) | `cd6dc7a2725ad855...` | 44/100 | 🟡 MEDIUM | **35/74** 🔴 |
| `cd9655a77201f73e69953ec5b53f898de41983c1b4dcedd0c431955b9c20b241` | ELF Binary (Linux executable) (ARM 32-bit) | `cd9655a77201f73e...` | 86/100 | 🔴 HIGH | **41/74** 🔴 |
| `ce3cb467257e402122e4ab5f3f40fefcbdb4a662664659672a38967ee8aaaad0` | ELF Binary (Linux executable) (x86-64 64-bit) | `ce3cb467257e4021...` | 45/100 | 🟡 MEDIUM | **38/74** 🔴 |
| `cef2362df38c68f27aaff24271ed5fcc444795971d1b06fbfbc183a61cf6e1a1` | ELF Binary (Linux executable) (ARM 32-bit) | `cef2362df38c68f2...` | 53/100 | 🟡 MEDIUM | **32/73** 🔴 |
| `cef714f762fe668a28a3df64c4651571638939aebdb5939e8ccf23d8fbd3b008` | ELF Binary (Linux executable) (x86-64 64-bit) | `cef714f762fe668a...` | 37/100 | 🟢 LOW | **19/75** 🔴 |
| `cf0b50b8b7a861c3490889683d857e50b54d0e4975678d58778bba800b589db8` | Shell Script | `cf0b50b8b7a861c3...` | 59/100 | 🟡 MEDIUM | **24/75** 🔴 |
| `cf8d2f6b2c8972d6418e690c06d538e1d81a28fc16ecf998897ea9a4976d61b3` | Shell Script | `cf8d2f6b2c8972d6...` | 52/100 | 🟡 MEDIUM | **6/74** 🔴 |
| `cfd7ad5fd929fbdef0af698ee1f7f1624ed46109a50125f7ab39b14bd84dfcac` | ELF Binary (Linux executable) (x86-64 64-bit) | `cfd7ad5fd929fbde...` | 45/100 | 🟡 MEDIUM | **39/74** 🔴 |
| `d02f97bf8d46da0f09d12d4703053fca5b8f703f9a63b1b0a850f005c0f001c3` | ELF Binary (Linux executable) (MIPS 32-bit) | `d02f97bf8d46da0f...` | 44/100 | 🟡 MEDIUM | **36/74** 🔴 |
| `d06f4d5357a82aa87794436260e6059397ac3d5e42d916ea8d898d34a9944bab` | Unknown binary | `d06f4d5357a82aa8...` | 0/100 | 🟢 LOW | 0/75 ✅ |
| `d0f5cafd9fb6a363a8b97c84a3546f601a4ba10d49cdd7dae418288caec6940b` | ELF Binary (Linux executable) (x86 32-bit) | `d0f5cafd9fb6a363...` | 53/100 | 🟡 MEDIUM | **34/75** 🔴 |
| `d1272c36897a7a76a35c07e47815c05a86b15138854438c104790e94d3e286b6` | ELF Binary (Linux executable) (x86 32-bit) | `d1272c36897a7a76...` | 41/100 | 🟡 MEDIUM | **29/75** 🔴 |
| `d16bffbd3ba31504aea1fc01e66e29ad5927830ea5e2cc49369e82a7c68ec5c0` | ELF Binary (Linux executable) (x86-64 64-bit) | `d16bffbd3ba31504...` | 45/100 | 🟡 MEDIUM | **39/74** 🔴 |
| `d1cac82f44b54b0fd244a9e4122811e9ae108a197c7a65a20fd2e7552683e68e` | ELF Binary (Linux executable) (AArch64 64-bit) | `d1cac82f44b54b0f...` | 44/100 | 🟡 MEDIUM | **35/75** 🔴 |
| `d44edce44672d1c036650973eb16ae1398e7ae936c3000e8a1342e49d97cec6d` | ELF Binary (Linux executable) (ARM 32-bit) | `d44edce44672d1c0...` | 64/100 | 🟡 MEDIUM | **35/75** 🔴 |
| `d45935ba4fc0213cff236e68a531c80aef0e40c5149866ec8435130e512b5e65` | ELF Binary (Linux executable) (x86-64 64-bit) | `d45935ba4fc0213c...` | 44/100 | 🟡 MEDIUM | **36/74** 🔴 |
| `d46555af1173d22f07c37ef9c1e0e74fd68db022f2b6fb3ab5388d2c5bc6a98e` | Bash Script | `d46555af1173d22f...` | 71/100 | 🔴 HIGH | **28/75** 🔴 |
| `d58ed4e7cf9ab3181cb59e18050cd9d4c41b334f0f07be08abe5bafed5c04069` | ELF Binary (Linux executable) (ARM 32-bit) | `d58ed4e7cf9ab318...` | 86/100 | 🔴 HIGH | **42/75** 🔴 |
| `d59a4194ec66b508697d67d71b69f74f590e8a8bb346507075b3ded56854a374` | ELF Binary (Linux executable) (ARM 32-bit) | `d59a4194ec66b508...` | 86/100 | 🔴 HIGH | **40/75** 🔴 |
| `d6f225d1c58a1ea7b4ee54afe26607b8f5d93c5ee3092e5ea4271ac7cc606890` | ELF Binary (Linux executable) (ARM 32-bit) | `d6f225d1c58a1ea7...` | 84/100 | 🔴 HIGH | **37/75** 🔴 |
| `d70f917e35813a7ae323e6b2b539d6dbbfc3a3a6599f1fed93430b14ca08b141` | ELF Binary (Linux executable) (ARM 32-bit) | `d70f917e35813a7a...` | 45/100 | 🟡 MEDIUM | **38/75** 🔴 |
| `d7f98e379c400c13340781ccb65017c000330824ea26680866b9d3e43d641721` | ELF Binary (Linux executable) (x86-64 64-bit) | `d7f98e379c400c13...` | 45/100 | 🟡 MEDIUM | **37/74** 🔴 |
| `d83cc3dfc7e0bad6f886c68810deadd43ab37f241c691787b3129ce6faada2bf` | Unknown binary | `d83cc3dfc7e0bad6...` | 0/100 | 🟢 LOW | Not in VT |
| `d844abcf0aeac0ca9bf79e8a504ea97f22d9c2e4c010e2da6a46a4c2743c5bb9` | ELF Binary (Linux executable) (ARM 32-bit) | `d844abcf0aeac0ca...` | 63/100 | 🟡 MEDIUM | **32/73** 🔴 |
| `d84ff228ed45e928bb596f87e9ca16f56d314ed26ba08d97e715c87a51661365` | Unknown binary | `d84ff228ed45e928...` | 0/100 | 🟢 LOW | Not in VT |
| `d8947327da3824306236e1d2a54316465f17147fa66ca7d113af1c3a62a1b709` | Bash Script | `d8947327da382430...` | 57/100 | 🟡 MEDIUM | **19/75** 🔴 |
| `daeb4dddaefa21f1e952b3a3e606f91d7c95955db3458730d30a0a218d005246` | ELF Binary (Linux executable) (ARM 32-bit) | `daeb4dddaefa21f1...` | 85/100 | 🔴 HIGH | **38/75** 🔴 |
| `daf823f9178b952c906e87afa36481de8978fcdeb3caf58bd1f0b397b1b706d2` | Shell Script | `daf823f9178b952c...` | 67/100 | 🟡 MEDIUM | **19/75** 🔴 |
| `db2b1183a337cdf116ec3158067f70502e4534b6c27dd3a984c0bacb030732d5` | ELF Binary (Linux executable) (x86-64 64-bit) | `db2b1183a337cdf1...` | 44/100 | 🟡 MEDIUM | **37/75** 🔴 |
| `dbb7ebb960dc0d5a480f97ddde3a227a2d83fcaca7d37ae672e6a0a6785631e9` | ELF Binary (Linux executable) (AArch64 64-bit) | `dbb7ebb960dc0d5a...` | 44/100 | 🟡 MEDIUM | **36/75** 🔴 |
| `dbf5373811d5d3efdadfee71741e311c06c7677cf4953deb0bf98e20af604bed` | ELF Binary (Linux executable) (x86 32-bit) | `dbf5373811d5d3ef...` | 40/100 | 🟡 MEDIUM | **26/75** 🔴 |
| `dc1d50597225317d5a9f93841f59c6f03ace0fbe217a23246c2e8be4841e49b8` | Shell Script | `dc1d50597225317d...` | 74/100 | 🔴 HIGH | **10/74** 🔴 |
| `dc8a54933fa0427b2dfa4988fb42251ffaa4be83d27c769d4ea9f64b7a473d64` | ELF Binary (Linux executable) (x86-64 64-bit) | `dc8a54933fa0427b...` | 44/100 | 🟡 MEDIUM | **35/75** 🔴 |
| `dcac02c71bd67e7ce708e2fad709059b817ebdde9796542ef16855de5c7b9a41` | ELF Binary (Linux executable) (ARM 32-bit) | `dcac02c71bd67e7c...` | 86/100 | 🔴 HIGH | **41/75** 🔴 |
| `de50ba349cff742b2515b561569f7ede1d7c37c0bccfc20e9c0cc58df2bc6401` | Unknown binary | `de50ba349cff742b...` | 0/100 | 🟢 LOW | Not in VT |
| `dedf88d0d429ac2540973b826624f09397a1bf905aa48800188c0b0b8390df2d` | Shell Script | `dedf88d0d429ac25...` | 60/100 | 🟡 MEDIUM | Not in VT |
| `df646ec1e142dbb41c6145d02aeda3322bd0b6addb1c338fa3a0116be7c9434f` | ELF Binary (Linux executable) (ARM 32-bit) | `df646ec1e142dbb4...` | 60/100 | 🟡 MEDIUM | **26/74** 🔴 |
| `df78602fd918d9e393d5d8aaf01fa76e01b615578cdbf513589319932fe3099b` | Shell Script | `df78602fd918d9e3...` | 57/100 | 🟡 MEDIUM | **18/75** 🔴 |
| `dfff309c7c3eb4d037cfab4db378e3ab91cba2cf30e74c1db0715a336c906b7b` | ELF Binary (Linux executable) (x86-64 64-bit) | `dfff309c7c3eb4d0...` | 31/100 | 🟢 LOW | **4/74** 🔴 |
| `e08d30163fa26b3785d00b9a95456cda74db2e95935e6288a0ce8e53ffbae5f5` | Unknown binary | `e08d30163fa26b37...` | 0/100 | 🟢 LOW | Not in VT |
| `e096bf51ba4bb7e4791166f7a35befb5a74b9ed2794f80ef7b913c6f16f7bd41` | Bash Script | `e096bf51ba4bb7e4...` | 74/100 | 🔴 HIGH | **35/75** 🔴 |
| `e0e21cf140a749c8b5a192067c7d57bec0ca935c5cfbd600bc4e8f6dbb2416a9` | ELF Binary (Linux executable) (MIPS 32-bit) | `e0e21cf140a749c8...` | 86/100 | 🔴 HIGH | **41/75** 🔴 |
| `e150a1ec81e8e93e1eae2c3a77e66ec6dbd6a3b460f89c1d08aecf422ee401a0` | Unknown binary | `e150a1ec81e8e93e...` | 0/100 | 🟢 LOW | 0/75 ✅ |
| `e20f675c8df2bf4abbe8868e0cf7e16869473c9d4fe22e8b8e52d458e9880ac6` | ELF Binary (Linux executable) (x86-64 64-bit) | `e20f675c8df2bf4a...` | 45/100 | 🟡 MEDIUM | **39/75** 🔴 |
| `e27e963b2b49cc758ddd65456d335d0183ca9ddc54349494d6a9f49d7c0603f4` | ELF Binary (Linux executable) (ARM 32-bit) | `e27e963b2b49cc75...` | 87/100 | 🔴 HIGH | **42/74** 🔴 |
| `e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `e3fcfcf7146caed0b23e2a2e2ecaa4d0b4ed898c74bc8ac6d5bf95bd28c65589` | ELF Binary (Linux executable) (x86-64 64-bit) | `e3fcfcf7146caed0...` | 44/100 | 🟡 MEDIUM | **36/75** 🔴 |
| `e479462010c2514b9fa8513bbd3d515fe665d58d6514f7e78411131ff3090ed9` | Shell Script | `e479462010c2514b...` | 80/100 | 🔴 HIGH | **25/75** 🔴 |
| `e48278fbe3d856e7c8e337eb92c75044bd2c36edb467a40b19d4830d0fd47357` | Shell Script | `e48278fbe3d856e7...` | 72/100 | 🔴 HIGH | **5/75** 🔴 |
| `e51c0db804508c31cb85c858eebb684d14d5386ca7ad733b97d460ef763546e7` | ELF Binary (Linux executable) (MIPS 32-bit) | `e51c0db804508c31...` | 43/100 | 🟡 MEDIUM | **33/75** 🔴 |
| `e59869b224e3485f299c1ce89d76b16c0d0f918e1b631777f91258a1c0a3a8af` | ELF Binary (Linux executable) (MIPS 32-bit) | `e59869b224e3485f...` | 86/100 | 🔴 HIGH | **39/73** 🔴 |
| `e5e997de5ae54daa05dd08d59e7ea85ef384ed2b13836d87f99cd8b2cc69f3b2` | ELF Binary (Linux executable) (ARM 32-bit) | `e5e997de5ae54daa...` | 30/100 | 🟢 LOW | Not in VT |
| `e60956d9926d18dad03ca3fdf71dfe8e1ac47300c8fe12a4248354c60fbfba66` | ELF Binary (Linux executable) (ARM 32-bit) | `e60956d9926d18da...` | 83/100 | 🔴 HIGH | **33/75** 🔴 |
| `e72bf443679c7600a770dcc08f9de1ac5a1325c9fe3c938485ad8634d9d21606` | ELF Binary (Linux executable) (x86 32-bit) | `e72bf443679c7600...` | 43/100 | 🟡 MEDIUM | **34/74** 🔴 |
| `e7ffadca7485550fa00a049f12f3e7e957f7fc19dae3229927af7cc39b13ba46` | ELF Binary (Linux executable) (unknown (e_machine=0x5d) 32-bit) | `e7ffadca7485550f...` | 87/100 | 🔴 HIGH | **44/75** 🔴 |
| `e8c0c3b714243b977d7279d191686a355c2ef73bcda1dbbca1c4f751f33c2286` | ELF Binary (Linux executable) (x86 32-bit) | `e8c0c3b714243b97...` | 46/100 | 🟡 MEDIUM | **40/74** 🔴 |
| `e93228129efcb6cb49794ab64e4ea6828b466f781ca1459b58ebfe3cd91a415e` | ELF Binary (Linux executable) (x86-64 64-bit) | `e93228129efcb6cb...` | 45/100 | 🟡 MEDIUM | **40/76** 🔴 |
| `e948036f1c3b3024a6864fa1c49332c80e1fd28484cf487233a50154ffe104f8` | ELF Binary (Linux executable) (x86-64 64-bit) | `e948036f1c3b3024...` | 44/100 | 🟡 MEDIUM | **36/74** 🔴 |
| `e981d296a7034bc03a3a84185b5ac07d26afc01004f55cafadfaad1c42d70f40` | ELF Binary (Linux executable) (RISC-V 64-bit) | `e981d296a7034bc0...` | 42/100 | 🟡 MEDIUM | **32/74** 🔴 |
| `e9e811df09f41652472bd50b45cb35fe890bb04746be051ce1d4443f4c7f69f4` | Unknown binary | `e9e811df09f41652...` | 0/100 | 🟢 LOW | Not in VT |
| `ea216a198d94c3c5543dc0a1bb6b09704be0491b052779e0fc19a6e372cfcae4` | ELF Binary (Linux executable) (ARM 32-bit) | `ea216a198d94c3c5...` | 30/100 | 🟢 LOW | Not in VT |
| `eaf9adb4bb80316a3aafceabc0f2ed2aed7c76cf134b9b7c66226fc4f003aa97` | ELF Binary (Linux executable) (x86-64 64-bit) | `eaf9adb4bb80316a...` | 45/100 | 🟡 MEDIUM | **38/74** 🔴 |
| `eb833c08985e773b44477dcea23305a8092bd59d4590734c9b3ebb008d7e59ce` | ELF Binary (Linux executable) (ARM 32-bit) | `eb833c08985e773b...` | 31/100 | 🟢 LOW | **4/75** 🔴 |
| `ebe891df3802d21c34d1821c5c772d77de4c6e71eb84690ec19aecb923a95aca` | ELF Binary (Linux executable) (x86-64 64-bit) | `ebe891df3802d21c...` | 45/100 | 🟡 MEDIUM | **38/75** 🔴 |
| `ec69d3e0d4d9e797c2942cd2aa177b269db94edf5bd104d7a8eb2ecc73029b4c` | ELF Binary (Linux executable) (MIPS 32-bit) | `ec69d3e0d4d9e797...` | 86/100 | 🔴 HIGH | **41/75** 🔴 |
| `ed555255a37cf5daec7f617af1c5553723b47376830c666bdf036f5ea9e979e8` | Shell Script | `ed555255a37cf5da...` | 62/100 | 🟡 MEDIUM | **30/75** 🔴 |
| `efe68f281085d381afbb5cf7292e4141c6e60481552a5a4b3d73dbd3a5f2b119` | Unknown binary | `efe68f281085d381...` | 0/100 | 🟢 LOW | Not in VT |
| `eff4cbad70d1a0cbf9c296ebb2ea16e25cf52cb961b278501081bd6a376f1652` | ELF Binary (Linux executable) (ARM 32-bit) | `eff4cbad70d1a0cb...` | 86/100 | 🔴 HIGH | **40/75** 🔴 |
| `f01cac66a63b3bfd7409e4bceef30973a813f6ed4e99958313657449b1c7490f` | ELF Binary (Linux executable) (x86-64 64-bit) | `f01cac66a63b3bfd...` | 45/100 | 🟡 MEDIUM | **39/74** 🔴 |
| `f02e6962e2c68d872cb05fccff53992cc90c52e8fe8a8ef9db5e610eea8d6b75` | ELF Binary (Linux executable) (MIPS 32-bit) | `f02e6962e2c68d87...` | 65/100 | 🟡 MEDIUM | **38/75** 🔴 |
| `f066d63e657d08a4df142b4815570c92963326da8a8f4e58c5964279ce6aa674` | ELF Binary (Linux executable) (x86-64 64-bit) | `f066d63e657d08a4...` | 46/100 | 🟡 MEDIUM | **41/75** 🔴 |
| `f0aa83bbbd2c75e2f71ec16029ee5fcfad59f3a8efa30a500b815f0f6c18d987` | ELF Binary (Linux executable) (x86-64 64-bit) | `f0aa83bbbd2c75e2...` | 43/100 | 🟡 MEDIUM | **34/74** 🔴 |
| `f11dd1e4a3d27eef85d44154d662ce94234ee71b54468aeb2c23edb30b74a5c5` | ELF Binary (Linux executable) (x86-64 64-bit) | `f11dd1e4a3d27eef...` | 45/100 | 🟡 MEDIUM | **37/74** 🔴 |
| `f18a1520de59c4f7bdacc41bfbecb29c0e5b01966c2ff7ca7f3ff114ec61a6d5` | Unknown binary | `f18a1520de59c4f7...` | 55/100 | 🟡 MEDIUM | **39/76** 🔴 |
| `f193db11dceb855f8b50a6dc966164199282a0a9eff24fa1d859913370205443` | ELF Binary (Linux executable) (x86-64 64-bit) | `f193db11dceb855f...` | 43/100 | 🟡 MEDIUM | **33/75** 🔴 |
| `f200744b6900aeb0a27df08c71fc28a7f07b0aee21e844beca214eb8c4ab58dd` | ELF Binary (Linux executable) (x86-64 64-bit) | `f200744b6900aeb0...` | 45/100 | 🟡 MEDIUM | **39/74** 🔴 |
| `f29c23e3ce0a393d9cd5927b4873e8b9a4a8800e4a1270abfd8f279ae4041729` | Bash Script | `f29c23e3ce0a393d...` | 74/100 | 🔴 HIGH | **36/75** 🔴 |
| `f2ca1bb6c7e907d06dafe4687e579fce76b37e4e93b7605022da52e6ccc26fd2` | Unknown binary | `f2ca1bb6c7e907d0...` | 0/100 | 🟢 LOW | 0/74 ✅ |
| `f2d28067948df3ba5410da3fb2ef41fc25c16884291cf5c4ef316ed7fb72fa5c` | ELF Binary (Linux executable) (x86-64 64-bit) | `f2d28067948df3ba...` | 46/100 | 🟡 MEDIUM | **40/74** 🔴 |
| `f304c1bfc082214a49bc57db5cf41acb86b11a5a192a56d29a2cae5035753418` | ELF Binary (Linux executable) (ARM 32-bit) | `f304c1bfc082214a...` | 38/100 | 🟢 LOW | **21/75** 🔴 |
| `f609b7d911ffd85f90fa6cbb8575a9db5c5a235b58182e31a85a5c767910e1f1` | ELF Binary (Linux executable) (x86-64 64-bit) | `f609b7d911ffd85f...` | 44/100 | 🟡 MEDIUM | **35/75** 🔴 |
| `f7134ec664ca003c740337cf7b2fbba1162430d86ca1d7a2b5c14fe0463d261b` | Unknown binary | `f7134ec664ca003c...` | 33/100 | 🟢 LOW | **33/75** 🔴 |
| `f746f461e20d92df054e1bdea69fe9b5b12324b0db96501f59fb4488057b8029` | ELF Binary (Linux executable) (x86-64 64-bit) | `f746f461e20d92df...` | 33/100 | 🟢 LOW | **8/73** 🔴 |
| `f772dbf0e0b8bc9e935686d287f63b6577a7a08110350b745ff8e066cb753b8b` | Unknown binary | `f772dbf0e0b8bc9e...` | 23/100 | 🟢 LOW | **34/75** 🔴 |
| `f78d895a557bad77fd20f8185e6c0f274b69c94519f54b2877c6a5695b9b9ae4` | Bash Script | `f78d895a557bad77...` | 59/100 | 🟡 MEDIUM | **24/74** 🔴 |
| `f8b973a2386d9095f12e0e6192b77c1b7e2408a4c48f56b33f9e3ef362a9935b` | ELF Binary (Linux executable) (AArch64 64-bit) | `f8b973a2386d9095...` | 39/100 | 🟢 LOW | **24/75** 🔴 |
| `f98dbadae30068adb731193506ff18a2d2aa22182902fae712e802eb3f1ec315` | Unknown binary | `f98dbadae30068ad...` | 0/100 | 🟢 LOW | 0/74 ✅ |
| `f9a1915d056acc36d5405d81c80d0065078b1e47d8003d41fcb823e9b2e27835` | ELF Binary (Linux executable) (x86 32-bit) | `f9a1915d056acc36...` | 44/100 | 🟡 MEDIUM | **35/75** 🔴 |
| `faa2d7bd3fdbbc72a47b9089b2e59cc2c6b60b33781debe1fcad34d54ea787a3` | ELF Binary (Linux executable) (x86-64 64-bit) | `faa2d7bd3fdbbc72...` | 44/100 | 🟡 MEDIUM | **36/75** 🔴 |
| `fab1754a61b7e16bb69883e2956615c2de9ec8b88fb265532ab71a5c8eedf4c4` | ELF Binary (Linux executable) (ARM 32-bit) | `fab1754a61b7e16b...` | 85/100 | 🔴 HIGH | **38/75** 🔴 |
| `fb16a7b6bac257b6f3e5bca7ccc0ebf083efc5aa8fd8e736521b81220a3f0e94` | ELF Binary (Linux executable) (x86-64 64-bit) | `fb16a7b6bac257b6...` | 40/100 | 🟡 MEDIUM | **26/75** 🔴 |
| `fba55fd42a6cb14c417c3922d09fbcd105bdce13aff48ef908e6a201174a535d` | ELF Binary (Linux executable) (x86-64 64-bit) | `fba55fd42a6cb14c...` | 44/100 | 🟡 MEDIUM | **37/75** 🔴 |
| `fbe93bd036a65ea3214e9f52f43f72769b701fcfc0bb4b9ce39bf39856c93908` | Unknown binary | `fbe93bd036a65ea3...` | 0/100 | 🟢 LOW | Not in VT |
| `fc63257f8f03c7bc6c780073a0e6995b6c9ea6aa4397f3efc757b1680ede3aff` | ELF Binary (Linux executable) (x86-64 64-bit) | `fc63257f8f03c7bc...` | 31/100 | 🟢 LOW | **4/75** 🔴 |
| `fc92d793f39a56303ba508982745a0042600fafafbf7ff2933ea50f11ee076d5` | Unknown binary | `fc92d793f39a5630...` | 33/100 | 🟢 LOW | **8/75** 🔴 |
| `fca5efd09faee22a53491950ae840aba2988eb402d277f32335a39005b4defe7` | Unknown binary | `fca5efd09faee22a...` | 0/100 | 🟢 LOW | 0/74 ✅ |
| `fd759e637d53562c98e78158f0e2637d7393c61cfc4cd548489344e663220119` | ELF Binary (Linux executable) (x86-64 64-bit) | `fd759e637d53562c...` | 46/100 | 🟡 MEDIUM | **42/75** 🔴 |
| `fd777ba283a28723e0634c7679224680b8499d438c885a755ebda8011fbf466a` | Bash Script | `fd777ba283a28723...` | 76/100 | 🔴 HIGH | **40/75** 🔴 |
| `fda0c9e0c70fd497a50a6b22d331803f3bc350629e684cd808f72384c28c96b3` | Unknown binary | `fda0c9e0c70fd497...` | 0/100 | 🟢 LOW | Not in VT |
| `fe3574a50efc3cebc591804ef3b34791171b0c76e8154decd02e19abbfd716af` | ELF Binary (Linux executable) (ARM 32-bit) | `fe3574a50efc3ceb...` | 39/100 | 🟢 LOW | **23/75** 🔴 |
| `fe9cc07233143bc2c61cbd6e3f5c61ecb31a696252b78ac7406bca60efa5f827` | Unknown binary | `fe9cc07233143bc2...` | 0/100 | 🟢 LOW | 0/74 ✅ |
| `ff0505f010971ddaa354ff717283644d446b6ae27bd9f8ce2ff4a7ea575d3d18` | ELF Binary (Linux executable) (unknown (e_machine=0x5d) 32-bit) | `ff0505f010971dda...` | 86/100 | 🔴 HIGH | **40/74** 🔴 |
| `tmp04fhcaag` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmp09p0g9iz` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmp0diql03z` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmp0htt2zey` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmp13ctnool` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmp19kwh_v9` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmp1ct1kkxh` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmp1n234_9q` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmp1r25_w58` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmp1t7k5nx1` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmp1t_oip1t` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmp1xvx6zh8` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmp24ulyw69` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmp2j233i9c` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmp2qxlb682` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmp2ry1dhyb` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmp2tj6p_2r` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmp2vz7s8np` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmp351obsr1` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmp39syowgu` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmp3dvqy4yq` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmp3eriqx7n` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmp3nxfs7ap` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmp3qwshhqt` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmp44pbi7w5` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmp49r3aeq6` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmp4jao0rgu` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmp4pv29du6` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmp4qb_2fti` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmp4vwws8i2` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmp50dvg29r` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmp558lh9s4` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmp5i00aab3` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmp5igdh257` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmp5n4shuq9` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmp62t1u87a` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmp65tn0nb1` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmp6h0sqy9p` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmp6p10hgj8` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmp6qqn5bwj` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmp6tchqb1q` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmp6ys7yvkk` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmp71detpof` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmp767cw132` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmp76tuvhhs` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmp7a0gdcb2` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmp7p9fcci7` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmp7pa7eiiz` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmp7sx0tfgb` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmp7wtv1m4d` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmp7x1j6cxt` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmp7xd9kfom` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmp813y8u55` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmp83l9vn93` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmp89qie4ru` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmp8a7xtlux` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmp8ct_pyga` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmp8ibw2_hn` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmp8m4udh9w` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmp8ngv2g4x` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmp8rss49y7` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmp8zzxs72g` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmp94b6791u` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmp9fn8ptmi` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmp9fu7wa33` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmp9rivrr76` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmp9z07m0oc` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmp_7noxl9c` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmp_bwpyzbp` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmp_ed9e5p2` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmp_ii1al45` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmp_p7t6hdr` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmp_xautpxu` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpajbeaqtm` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpap22esbx` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpatf8n0_e` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpau73__w9` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpawg7vxl1` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpaz4pldzh` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpb_iidh2v` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpbanmb0uy` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpbi_mpq0v` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpbysdiemq` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpbzn_u9by` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpc1nx1y03` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpc2ge206k` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpc3rm3abv` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpc7t1o1ba` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpc9xtoclb` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpcgwsmp7d` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpcijwta8v` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpcki4t35q` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpcpcyp0oq` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpcpiye66f` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpd6fhvb6b` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpd9jdz0o9` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpd9oe6a4q` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpdax297og` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpde4zci8m` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpdfkq7wle` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpdiuf27u1` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpdlt82tif` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpdrv8mobo` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpdtp9kn_6` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpdwccfdpz` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpe64ad3xb` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpefup6nph` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpery6io5k` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpf5i2ficq` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpf7u5qnw2` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpf_5uvt6t` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpfbl6xshb` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpfk30_kt1` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpfp39d1vx` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpftjelxrv` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpfvk7c86s` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpfw7d11rq` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpgbsl4yme` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpgmhbt9n8` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpgmhtj3l4` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmph0z5bqd1` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmph1ej303r` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmph6nd_mo6` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmph7he3r7s` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmphv80d_i7` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmphyxq1p82` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpi3ii_sne` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpi569c1zs` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpi_8af02b` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpibaajbco` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpioyrmajz` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpj1tsxcv6` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpj3400vj6` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpjhtlj5fa` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpjj8g3czl` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpjumcsxpf` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpjvt4nagk` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpjy31kwro` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpk118wfj9` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpkbb_l5w4` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpkl80yfqh` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpko26kpjb` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpkvhxx054` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpl0xtqx1k` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpl339ev0c` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpl6ax_vxc` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpl7apayqa` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpl_5jlk0u` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmplemvnf3l` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmplg4i2o4i` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmplhrxhc4d` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpm3ngdg4t` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpm_v8uig3` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpmc44hu_p` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpme_yv272` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpmg8etrr8` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpmiy7y2q7` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpmklpy36k` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpmknv1kug` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpn81tmdfj` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpn__atfgs` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpne6cj599` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpnisvuzjm` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpnnamkgxl` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpnnvfnp2p` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpnogcez_x` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpnrk6sgau` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpnvagwuzr` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpnxjwmq5h` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpo2lewowq` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpo5q86tzt` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpodlv5v42` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpoo9e3aje` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpos0tbb9r` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpotf9qx8a` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpoyez2pbn` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpp1zscacs` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmppcntk1_4` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmppght2uja` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmppk840fg8` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpq5z0363j` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpq674gz4q` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpq_xg38et` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpqk0c9c0o` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpqow102u6` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpqvrjxqa8` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpqy3ty8gs` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpramkajxz` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmprdo5ycm7` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmprrhsvipt` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmprzrqqo2t` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpsjh3xark` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpsl6dyspn` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpsmhq06mu` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpsn1_bzrt` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpstbbgleb` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpsvr5jt3m` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpszs4dit6` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpszy19c_o` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpt2hbd00v` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmptaw2l0d3` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpteokfva8` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmptgqzee0m` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpthklxiab` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmptr4b3mrk` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmptrev15cy` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmptwf4_jmo` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmptx4yq8xk` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpufn8itnd` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpv4ik5xks` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpvsmm2jfh` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpw41vbrt1` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpw6v7bnxa` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpw_gty_4j` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpwadjhk8_` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpweb9aqfh` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpwgtdq6sh` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpwhl83mba` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpwi_fa0xs` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpwimy2evr` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpwjjou8aq` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpwmwel4vl` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpwo5ok1ri` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpwq61v99_` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpwxkc6n7v` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpx19i6l3b` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpx54r7z5t` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpx7smpym6` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpx_fhkfws` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpxm3upq8r` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpxo7jdfke` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpxtfvqq59` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpxtrg25u4` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpy9yr05rc` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpyd2svsny` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpyeku8hs0` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpyi6hnnre` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpyod5kzf7` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpyp487jfp` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpz5x3yd9v` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpz6dhiesd` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpz95zbg8f` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpzc663i2_` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpzeho7h1m` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpzk0h_ep_` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpzk_884sk` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpzlkzb_09` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |
| `tmpzo1rmb5x` | EMPTY — Zero-byte file. Upload attempt captured by Cowrie but no pay... | `e3b0c44298fc1c14...` | 0/100 | 🟢 LOW | Not in VT |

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

_`20d4672f40c452d53b41227f669c481703677e302954c52158515f7003d2fb27` (20d4672f40c452d53b41227f...)_
- `Download via wget` — `wget`
- `Download via curl` — `curl`
- `Execution from /tmp` — `/tmp/bot`
- `chmod +x (make executable)` — `chmod +x`
- `Cron persistence` — `crontab`
- `RC script persistence` — `/etc/rc.`
- `Systemd persistence` — `systemctl enable`
- `IP:Port (possible C2)` — `64.89.161[.]96:55487`

_`281b6748325cd5ae11a81ab0177f800d37dc709ed1348baa3e15a39d4fd81fc0` (281b6748325cd5ae11a81ab0...)_
- `Download via wget` — `wget`
- `Download via curl` — `curl`
- `Download via TFTP` — `tftp`
- `chmod +x (make executable)` — `chmod +x`
- `IP:Port (possible C2)` — `168.220.248[.]106:9087`

_`30e0cb05a8c207c4084adaeb2906cbb8119b3d638999a73d4635e333e09cc0f6` (30e0cb05a8c207c4084adaeb...)_
- `Download via wget` — `wget`
- `Download via curl` — `curl`
- `Execution from /tmp` — `/tmp/bot`
- `chmod +x (make executable)` — `chmod +x`
- `Cron persistence` — `crontab`
- `RC script persistence` — `/etc/rc.`
- `Systemd persistence` — `systemctl enable`
- `IP:Port (possible C2)` — `64.89.160[.]222:55487`

_`378d2c4805956c99701a68bc06c815ca60cd73d0bf2c675a1090ecfea1aa5156` (378d2c4805956c99701a68bc...)_
- `Download via wget` — `wget`
- `Download via curl` — `curl`
- `Execution from /tmp` — `/tmp/bot`
- `chmod +x (make executable)` — `chmod +x`
- `Cron persistence` — `crontab`
- `RC script persistence` — `/etc/rc.`
- `Systemd persistence` — `systemctl enable`
- `IP:Port (possible C2)` — `64.89.161[.]96:55487`

_`3ad48bae18b7ea8e7ffe3608b6eeaa4673b6ff47e9e6a21def774eecba66364a` (3ad48bae18b7ea8e7ffe3608...)_
- `Download via wget` — `wget`
- `Download via curl` — `curl`
- `Download via TFTP` — `tftp`
- `Download via ftpget` — `ftpget`
- `Execution from /tmp` — `/tmp/condi`
- `IP:Port (possible C2)` — `255.255.255[.]255:1900`

_`3e5586f6993bed97ae83472729a872385ddfde061e3c9eed7fbdeb401b738fde` (3e5586f6993bed97ae834727...)_
- `Download via wget` — `wget`
- `Download via curl` — `curl`
- `Execution from /tmp` — `/tmp/bot`
- `chmod +x (make executable)` — `chmod +x`
- `Cron persistence` — `crontab`
- `RC script persistence` — `/etc/rc.`
- `Systemd persistence` — `systemctl enable`
- `IP:Port (possible C2)` — `64.89.160[.]222:55487`

_`3e724458a4b817aad81a70746f397fc4830da3ab02d465f53dcf8e6af9a8391e` (3e724458a4b817aad81a7074...)_
- `Download via wget` — `wget`
- `Download via curl` — `curl`
- `Execution from /tmp` — `/tmp/bot`
- `chmod +x (make executable)` — `chmod +x`
- `Cron persistence` — `crontab`
- `RC script persistence` — `/etc/rc.`
- `Systemd persistence` — `systemctl enable`
- `IP:Port (possible C2)` — `64.89.161[.]96:55487`

_`3f17516cc8a591208afb7c49e156643dee6428a238b1d50a7be0443f4a866d24` (3f17516cc8a591208afb7c49...)_
- `Download via wget` — `wget`
- `Download via curl` — `curl`
- `Execution from /tmp` — `/tmp/.g_`
- `IP:Port (possible C2)` — `176.65.134[.]119:80`

_`3fec53dd698970ed0dec1ce1557818403acc6e0044df1a0f424f14fc45e7fe23` (3fec53dd698970ed0dec1ce1...)_
- `Download via wget` — `wget`
- `Download via curl` — `curl`
- `RC script persistence` — `/etc/rc.`
- `IP:Port (possible C2)` — `143.203.219[.]50:87`

_`488cd4b95923b20587debbd1a747d9e04b85b3ff2b274e36660401e194576626` (488cd4b95923b20587debbd1...)_
- `Download via wget` — `wget`
- `Download via curl` — `curl`
- `Execution from /tmp` — `/tmp/bot`
- `chmod +x (make executable)` — `chmod +x`
- `Cron persistence` — `crontab`
- `RC script persistence` — `/etc/rc.`
- `Systemd persistence` — `systemctl enable`
- `IP:Port (possible C2)` — `64.89.160[.]222:55487`

_`4c463687adab59995dc46225c0df38a12da6ffd828b1a46a162e75ba604897ad` (4c463687adab59995dc46225...)_
- `Download via wget` — `wget`
- `Download via curl` — `curl`
- `Execution from /tmp` — `/tmp/bot`
- `chmod +x (make executable)` — `chmod +x`
- `Cron persistence` — `crontab`
- `RC script persistence` — `/etc/rc.`
- `Systemd persistence` — `systemctl enable`
- `IP:Port (possible C2)` — `64.89.160[.]222:55487`

_`51caf63a51a28343a2766566ece2c8d83725de5000c5420ccf491bb5bf2ebe39` (51caf63a51a28343a2766566...)_
- `Download via wget` — `wget`
- `Download via curl` — `curl`
- `Execution from /tmp` — `/tmp/bot`
- `chmod +x (make executable)` — `chmod +x`
- `Cron persistence` — `crontab`
- `RC script persistence` — `/etc/rc.`
- `Systemd persistence` — `systemctl enable`
- `IP:Port (possible C2)` — `64.89.160[.]222:55487`

_`586960df8bf559ffbba600f11917a99baed4a875cb7faa5eabc060bcde67277b` (586960df8bf559ffbba600f1...)_
- `Download via wget` — `wget`
- `Download via curl` — `curl`
- `chmod +x (make executable)` — `chmod +x`

_`588390c5d2115707e120fd4286c61216ca80b02f33610669875083edf1671262` (588390c5d2115707e120fd42...)_
- `Download via wget` — `wget`
- `Download via curl` — `curl`
- `Execution from /tmp` — `/tmp/bot`
- `chmod +x (make executable)` — `chmod +x`
- `Cron persistence` — `crontab`
- `RC script persistence` — `/etc/rc.`
- `Systemd persistence` — `systemctl enable`
- `IP:Port (possible C2)` — `64.89.161[.]96:55487`

_`591e135c571321fed659c2d5a763a4685333e2b1bccd35d19e51a1196878c01f` (591e135c571321fed659c2d5...)_
- `Download via wget` — `wget`
- `Download via curl` — `curl`
- `Execution from /tmp` — `/tmp/bot`
- `chmod +x (make executable)` — `chmod +x`
- `Cron persistence` — `crontab`
- `RC script persistence` — `/etc/rc.`
- `Systemd persistence` — `systemctl enable`
- `IP:Port (possible C2)` — `64.89.160[.]222:55487`

_`5a85f6400740f096bfa7a7bf8ad7439a6c44dee83336701daca96b47c3e1472e` (5a85f6400740f096bfa7a7bf...)_
- `Execution from /tmp` — `/tmp/.syslogd`
- `RC script persistence` — `/etc/rc.`
- `Systemd persistence` — `systemctl enable`
- `Crypto miner binary` — `xmrig`

_`5b73969e4df42bd57becfd96fdc5ce13873c48995a19a877bf3030e1399fbf2c` (5b73969e4df42bd57becfd96...)_
- `Download via wget` — `wget`
- `Download via curl` — `curl`
- `Execution from /tmp` — `/tmp/.XXXXXXXX`
- `chmod +x (make executable)` — `chmod +x`

_`60c3986439f423123eeb6e04e04dac447883863fe79dd8b664283cc4d20ec96d` (60c3986439f423123eeb6e04...)_
- `Download via wget` — `wget`
- `Download via curl` — `curl`
- `Download via TFTP` — `tftp`
- `chmod +x (make executable)` — `chmod +x`
- `Cron persistence` — `crontab`
- `RC script persistence` — `/etc/rc.`
- `IP:Port (possible C2)` — `239.255.255[.]250:1900`
- `Botnet keyword` — `botnet`
- `Crypto miner binary` — `xmrig`

_`61aeef0d535d309f4bdda6278a7da4ef9d67674a46b619065b88171ee5c0f581` (61aeef0d535d309f4bdda627...)_
- `Download via wget` — `wget`
- `Download via curl` — `curl`
- `chmod +x (make executable)` — `chmod +x`

_`62e3e86a7586174df485af5936639769971cfc62fd9d0f2d5385d5bfa61ea88c` (62e3e86a7586174df485af59...)_
- `Download via wget` — `wget`
- `Download via curl` — `curl`
- `Download via TFTP` — `tftp`
- `chmod +x (make executable)` — `chmod +x`
- `Cron persistence` — `crontab`
- `IP:Port (possible C2)` — `255.255.255[.]255:1900`
- `Crypto miner binary` — `xmrig`

_`67e823012241f46e78bf12ced9526ce9719ca21a0a4b3b4f52db62f16e5ec557` (67e823012241f46e78bf12ce...)_
- `Download via wget` — `wget`
- `Download via curl` — `curl`
- `Execution from /tmp` — `/tmp/bot`
- `chmod +x (make executable)` — `chmod +x`
- `Cron persistence` — `crontab`
- `RC script persistence` — `/etc/rc.`
- `Systemd persistence` — `systemctl enable`
- `IP:Port (possible C2)` — `64.89.160[.]222:55487`

_`6980031c9f60b74691308715d5fa94fe6265c86d6b2c9b9f41004f41c618dbe8` (6980031c9f60b74691308715...)_
- `Download via wget` — `wget`
- `Download via curl` — `curl`
- `Execution from /tmp` — `/tmp/.kworker`
- `chmod +x (make executable)` — `chmod +x`
- `Cron persistence` — `crontab`
- `RC script persistence` — `/etc/rc.`
- `Systemd persistence` — `systemctl enable`
- `IP:Port (possible C2)` — `64.89.161[.]96:55487`

_`6d1fe6ab3cd04ca5d1ab790339ee2b6577553bc042af3b7587ece0c195267c9b` (6d1fe6ab3cd04ca5d1ab7903...)_
- `Execution from /tmp` — `/tmp/ktx`
- `chmod +x (make executable)` — `chmod +x`
- `Base64 decode (obfuscation)` — `base64 -d`
- `RC script persistence` — `/etc/rc.`
- `SSH key manipulation` — `.ssh/authorized_keys`
- `System recon (uname)` — `uname -a`
- `IRC PRIVMSG (C2 comms)` — `PRIVMSG`
- `Crypto miner binary` — `minerd`
- `Destructive rm -rf /` — `rm -rf /`

_`732e796d24da151af2e4ad54d5706248aefe86686f83e5033c7ca8dd19e97954` (732e796d24da151af2e4ad54...)_
- `Download via wget` — `wget`
- `Download via curl` — `curl`
- `Execution from /tmp` — `/tmp/bot`
- `chmod +x (make executable)` — `chmod +x`
- `Cron persistence` — `crontab`
- `RC script persistence` — `/etc/rc.`
- `Systemd persistence` — `systemctl enable`
- `IP:Port (possible C2)` — `64.89.160[.]222:55487`

_`73695282607747038a31f516e3f8310a67ae6f2f9e4a0b90b55a40f77272e559` (73695282607747038a31f516...)_
- `Download via wget` — `wget`
- `Download via curl` — `curl`
- `Execution from /tmp` — `/tmp/bot`
- `chmod +x (make executable)` — `chmod +x`
- `Cron persistence` — `crontab`
- `RC script persistence` — `/etc/rc.`
- `Systemd persistence` — `systemctl enable`
- `IP:Port (possible C2)` — `64.89.160[.]222:55487`

_`773dbd8af231023be6f8d9183e5dcafe78a57550b3050eee11b61d73e82a61d9` (773dbd8af231023be6f8d918...)_
- `Download via wget` — `wget`
- `Download via curl` — `curl`
- `chmod +x (make executable)` — `chmod +x`
- `Destructive rm -rf /` — `rm -rf /`

_`7766739193c449206ea63751d23551e2057e4de80f6befaeb7a24eaeb63a5ee1` (7766739193c449206ea63751...)_
- `Download via wget` — `wget`
- `Download via curl` — `curl`
- `Execution from /tmp` — `/tmp/bot`
- `chmod +x (make executable)` — `chmod +x`
- `Cron persistence` — `crontab`
- `RC script persistence` — `/etc/rc.`
- `Systemd persistence` — `systemctl enable`
- `IP:Port (possible C2)` — `64.89.161[.]96:55487`

_`7a208815a33bd0cdd8c17129108e55bf1a49e8a57846bc53135759bd045bf9e0` (7a208815a33bd0cdd8c17129...)_
- `Download via wget` — `wget`
- `Download via curl` — `curl`
- `chmod +x (make executable)` — `chmod +x`

_`7a4a3a129b726b531941b41d734521e8905d57a57a7e8a0a7e5dff41ed22f6ba` (7a4a3a129b726b531941b41d...)_
- `Download via wget` — `wget`
- `Download via curl` — `curl`
- `Download via TFTP` — `tftp`
- `Download via ftpget` — `ftpget`
- `Execution from /tmp` — `/tmp/condi`
- `IP:Port (possible C2)` — `255.255.255[.]255:1900`

_`7b1cbba56bb80e185cdf2097f5716c31d7e0f88f28ad7220b3b5a2cf73859ec8` (7b1cbba56bb80e185cdf2097...)_
- `Download via wget` — `wget`
- `Download via curl` — `curl`
- `chmod +x (make executable)` — `chmod +x`

_`7e76874a7c3612f333e1dfb68a9d35c111b5f138df4941f7a6005d6c1ebb83bc` (7e76874a7c3612f333e1dfb6...)_
- `Download via wget` — `wget`
- `Download via curl` — `curl`
- `Download via TFTP` — `tftp`
- `chmod +x (make executable)` — `chmod +x`
- `Cron persistence` — `crontab`
- `RC script persistence` — `/etc/rc.`
- `Systemd persistence` — `systemctl enable`

_`7fd2bd41e693e49cd09260d85864709cc8066f9681b3c2014d9241f128694915` (7fd2bd41e693e49cd09260d8...)_
- `Download via wget` — `wget`
- `Download via curl` — `curl`
- `IP:Port (possible C2)` — `94.154.43[.]231:3001`

_`806c1a4193780bbdfdc3db8606747edf12cdc16e8b38e318ed86928c5ce95457` (806c1a4193780bbdfdc3db86...)_
- `Download via wget` — `wget`
- `Download via curl` — `curl`
- `chmod +x (make executable)` — `chmod +x`
- `Systemd persistence` — `systemctl enable`

_`80ef3c6e9929ca834a0a4b5ce2f833689a69e32f3748083e215e24dbc72831f1` (80ef3c6e9929ca834a0a4b5c...)_
- `Download via wget` — `wget`
- `Download via curl` — `curl`
- `Execution from /tmp` — `/tmp/bot`
- `chmod +x (make executable)` — `chmod +x`
- `Cron persistence` — `crontab`
- `RC script persistence` — `/etc/rc.`
- `Systemd persistence` — `systemctl enable`
- `IP:Port (possible C2)` — `64.89.160[.]222:55487`

_`81760addaf68ddd3c15a24e180a2991f6fb4ab330a1650e0a363760cd0c36560` (81760addaf68ddd3c15a24e1...)_
- `Download via wget` — `wget`
- `Execution from /tmp` — `/tmp/.sshd`
- `chmod +x (make executable)` — `chmod +x`
- `Cron persistence` — `crontab`
- `IP:Port (possible C2)` — `91.199.133[.]133:8080`

_`885eedb41d5008249366afbedb69879cb793555ed0594b9bfa7f61f0cecfb0c6` (885eedb41d5008249366afbe...)_
- `Execution from /tmp` — `/tmp/.X11-unix`
- `Cron persistence` — `crontab`
- `IP:Port (possible C2)` — `255.255.255[.]255:1900`

_`88d028a54a136782982817d1d93c89b075b7f04897b0c0681311add7c8712eb6` (88d028a54a136782982817d1...)_
- `Download via wget` — `wget`
- `Download via curl` — `curl`
- `Download via TFTP` — `tftp`
- `Download via ftpget` — `ftpget`
- `Execution from /tmp` — `/tmp/condi`
- `IP:Port (possible C2)` — `255.255.255[.]255:1900`

_`8f96d5a5cd41a687f19e53ba7d9f2dc649227b9d27af957e55c480ea22cb30a3` (8f96d5a5cd41a687f19e53ba...)_
- `Download via wget` — `wget`
- `Download via curl` — `curl`
- `Download via TFTP` — `tftp`
- `chmod +x (make executable)` — `chmod +x`
- `IP:Port (possible C2)` — `168.220.248[.]106:9087`

_`941efe52eb858311653bf2c1e855555cf735896d500f11ea90aaf7e93d1faa3f` (941efe52eb858311653bf2c1...)_
- `Download via wget` — `wget`
- `Download via curl` — `curl`
- `Execution from /tmp` — `/tmp/bot`
- `chmod +x (make executable)` — `chmod +x`
- `Cron persistence` — `crontab`
- `RC script persistence` — `/etc/rc.`
- `Systemd persistence` — `systemctl enable`
- `IP:Port (possible C2)` — `64.89.160[.]222:55487`

_`945afece38f108d7c1c5c71e785fbf452f7de803ca1f207e6eae1f9dd3d5ae80` (945afece38f108d7c1c5c71e...)_
- `Download via wget` — `wget`
- `Download via curl` — `curl`
- `Execution from /tmp` — `/tmp/bot`
- `chmod +x (make executable)` — `chmod +x`
- `Cron persistence` — `crontab`
- `RC script persistence` — `/etc/rc.`
- `Systemd persistence` — `systemctl enable`
- `IP:Port (possible C2)` — `64.89.160[.]222:55487`

_`98792483aed3a9e0105cdaca1d5208916c07c45e0c46229e221a753fe3db0d30` (98792483aed3a9e0105cdaca...)_
- `Download via wget` — `wget`
- `Download via curl` — `curl`
- `Execution from /tmp` — `/tmp/bot`
- `chmod +x (make executable)` — `chmod +x`
- `Cron persistence` — `crontab`
- `RC script persistence` — `/etc/rc.`
- `Systemd persistence` — `systemctl enable`
- `IP:Port (possible C2)` — `64.89.161[.]96:55487`

_`9c67e4693e9c4cbcc2daadb3a09722977c4b5f90c31c7a5815d8be4ba371dc3f` (9c67e4693e9c4cbcc2daadb3...)_
- `Download via wget` — `wget`
- `Download via curl` — `curl`
- `Execution from /tmp` — `/tmp/browser`
- `chmod +x (make executable)` — `chmod +x`

_`a2e4bffad60c28b5b7014035c42a4af7d3186fc0ce19fba0695d506ee2787796` (a2e4bffad60c28b5b7014035...)_
- `Download via curl` — `curl`
- `Cron persistence` — `crontab`
- `Passwd file access` — `/etc/passwd`
- `Shadow file access` — `/etc/shadow`
- `System recon (uname)` — `uname -a`

_`a48c84f1ce12eecb900ffee1e4c62338986eb771c873e58799fb4b3c3be7e26c` (a48c84f1ce12eecb900ffee1...)_
- `Download via wget` — `wget`
- `Download via curl` — `curl`
- `Execution from /tmp` — `/tmp/.kworker`
- `chmod +x (make executable)` — `chmod +x`
- `Cron persistence` — `crontab`
- `RC script persistence` — `/etc/rc.`
- `Systemd persistence` — `systemctl enable`
- `IP:Port (possible C2)` — `64.89.161[.]96:55487`

_`a68a4a508a26b77c50c15243812abfc34188cb2c2459fd97d8f0ff80277dbd02` (a68a4a508a26b77c50c15243...)_
- `Download via wget` — `wget`
- `Download via curl` — `curl`
- `Execution from /tmp` — `/tmp/bot`
- `chmod +x (make executable)` — `chmod +x`
- `Cron persistence` — `crontab`
- `RC script persistence` — `/etc/rc.`
- `Systemd persistence` — `systemctl enable`
- `IP:Port (possible C2)` — `64.89.161[.]96:55487`

_`a9a88341ffe047b961e0ee3f2a50b4b1322dcae176aa690fadfcd24c7c67cb52` (a9a88341ffe047b961e0ee3f...)_
- `Download via curl` — `curl`
- `Cron persistence` — `crontab`
- `Passwd file access` — `/etc/passwd`
- `Shadow file access` — `/etc/shadow`
- `SSH key manipulation` — `.ssh/authorized_keys`

_`a9b88512ba552d7c5f283e2e1e070428b0f99db8c4c3b761a51aa2cb0af81015` (a9b88512ba552d7c5f283e2e...)_
- `Download via wget` — `wget`
- `Download via curl` — `curl`
- `Execution from /tmp` — `/tmp/bot`
- `chmod +x (make executable)` — `chmod +x`
- `Cron persistence` — `crontab`
- `RC script persistence` — `/etc/rc.`
- `Systemd persistence` — `systemctl enable`
- `IP:Port (possible C2)` — `64.89.161[.]96:55487`

_`aa92fb3015e189bd59372a0fb43708d6127f936e7a4ede2c424d906023e0cfbe` (aa92fb3015e189bd59372a0f...)_
- `Download via wget` — `wget`
- `Download via curl` — `curl`
- `Execution from /tmp` — `/tmp/bot`
- `chmod +x (make executable)` — `chmod +x`
- `Cron persistence` — `crontab`
- `RC script persistence` — `/etc/rc.`
- `Systemd persistence` — `systemctl enable`
- `IP:Port (possible C2)` — `64.89.160[.]222:55487`

_`b0215599b23e675722bc4fa164ddd1ae79d25fe38d3af14852798183425e8d30` (b0215599b23e675722bc4fa1...)_
- `Download via wget` — `wget`
- `Download via curl` — `curl`
- `Execution from /tmp` — `/tmp/bot`
- `chmod +x (make executable)` — `chmod +x`
- `Cron persistence` — `crontab`
- `RC script persistence` — `/etc/rc.`
- `Systemd persistence` — `systemctl enable`
- `IP:Port (possible C2)` — `64.89.161[.]96:55487`

_`b1633346a694467b99d9596fe36d0cc88ff1f82f8e86f1c53d3218de1839a43e` (b1633346a694467b99d9596f...)_
- `Download via curl` — `curl`
- `chmod +x (make executable)` — `chmod +x`
- `Systemd persistence` — `systemctl enable`

_`b18ef28c6c0ab3b74f2eb936fe611ecab8ac0527d0ce9da11eb029c69eb4b32a` (b18ef28c6c0ab3b74f2eb936...)_
- `Download via wget` — `wget`
- `Download via curl` — `curl`
- `RC script persistence` — `/etc/rc.`
- `IP:Port (possible C2)` — `143.203.219[.]50:87`

_`b25c3c740aead577c7c89894e80ee57c63d5acd78e62d789213fda023bfbaf3c` (b25c3c740aead577c7c89894...)_
- `Download via wget` — `wget`
- `Download via curl` — `curl`
- `chmod +x (make executable)` — `chmod +x`

_`b694d9c69417fe8514f2ab80e7f73af18e0653ca774e4eb14c74a3775d69cc4a` (b694d9c69417fe8514f2ab80...)_
- `Download via wget` — `wget`
- `Download via curl` — `curl`
- `chmod +x (make executable)` — `chmod +x`

_`b6abe7085fc26a157f98d78061026d2c7c9f7a887613b85e55788fbb5cfa6922` (b6abe7085fc26a157f98d780...)_
- `Download via wget` — `wget`
- `Download via curl` — `curl`
- `chmod +x (make executable)` — `chmod +x`

_`b992e0488abed5c19f215626dee38cc4b7b92b918ab194e276924a462aa97c3f` (b992e0488abed5c19f215626...)_
- `Download via wget` — `wget`
- `Download via curl` — `curl`
- `Execution from /tmp` — `/tmp/bot`
- `chmod +x (make executable)` — `chmod +x`
- `Cron persistence` — `crontab`
- `RC script persistence` — `/etc/rc.`
- `Systemd persistence` — `systemctl enable`
- `IP:Port (possible C2)` — `64.89.161[.]96:55487`

_`bcc130d7635ef1ef7350d3135bf3e4abb606dce75f1972636144f96b12839425` (bcc130d7635ef1ef7350d313...)_
- `Download via wget` — `wget`
- `Download via curl` — `curl`
- `chmod +x (make executable)` — `chmod +x`

_`bcfbd1d0c98844ddd4795a6df4e6431a494a0320c72413f188b50140cd30f506` (bcfbd1d0c98844ddd4795a6d...)_
- `Download via wget` — `wget`
- `Download via curl` — `curl`
- `Execution from /tmp` — `/tmp/bot`
- `chmod +x (make executable)` — `chmod +x`
- `Cron persistence` — `crontab`
- `RC script persistence` — `/etc/rc.`
- `Systemd persistence` — `systemctl enable`
- `IP:Port (possible C2)` — `64.89.160[.]222:55487`

_`bd065fb5504cd702dba8d6216d836617021e25be3002dc0bc8db43402ba7af55` (bd065fb5504cd702dba8d621...)_
- `Download via wget` — `wget`
- `Download via curl` — `curl`
- `Execution from /tmp` — `/tmp/bot`
- `chmod +x (make executable)` — `chmod +x`
- `Cron persistence` — `crontab`
- `RC script persistence` — `/etc/rc.`
- `Systemd persistence` — `systemctl enable`
- `IP:Port (possible C2)` — `64.89.161[.]96:55487`

_`bd0de49bbbe6144e75577270eb49d84b7e504fd213cf79ca067c18274248b893` (bd0de49bbbe6144e75577270...)_
- `Download via wget` — `wget`
- `Download via curl` — `curl`
- `Download via TFTP` — `tftp`
- `Download via ftpget` — `ftpget`
- `Execution from /tmp` — `/tmp/.m_http`
- `chmod +x (make executable)` — `chmod +x`
- `Base64 decode (obfuscation)` — `base64 -d`
- `Cron persistence` — `crontab`
- `RC script persistence` — `/etc/rc.`
- `Systemd persistence` — `systemctl enable`
- `Botnet keyword` — `Botnet`

_`c0523063abe84c4064e3fad4f5503f9a7ea500420ddf909ef4ae1979da45cc15` (c0523063abe84c4064e3fad4...)_
- `Download via wget` — `wget`
- `Download via curl` — `curl`
- `Execution from /tmp` — `/tmp/bins.sh`
- `chmod +x (make executable)` — `chmod +x`

_`c8545034cd4fe71eeadb24dacddc5da95c4311c7112c299f1325801f3e06f928` (c8545034cd4fe71eeadb24da...)_
- `Download via wget` — `wget`
- `Download via curl` — `curl`
- `Download via TFTP` — `tftp`
- `Download via ftpget` — `ftpget`
- `Execution from /tmp` — `/tmp/condi`
- `IP:Port (possible C2)` — `255.255.255[.]255:1900`

_`c86da460d1d2ff18647ad8d99d08b029e69764f253a635f565d42c3f00555ee4` (c86da460d1d2ff18647ad8d9...)_
- `Download via wget` — `wget`
- `Download via curl` — `curl`
- `Execution from /tmp` — `/tmp/bot`
- `chmod +x (make executable)` — `chmod +x`
- `Cron persistence` — `crontab`
- `RC script persistence` — `/etc/rc.`
- `Systemd persistence` — `systemctl enable`
- `IP:Port (possible C2)` — `64.89.161[.]96:55487`

_`cb1c3496202d7eb1803dc24fbecc332a245b52878084c1af23c2cca3ea52de09` (cb1c3496202d7eb1803dc24f...)_
- `Download via wget` — `wget`
- `Download via curl` — `curl`
- `Execution from /tmp` — `/tmp/bot`
- `chmod +x (make executable)` — `chmod +x`
- `Cron persistence` — `crontab`
- `RC script persistence` — `/etc/rc.`
- `Systemd persistence` — `systemctl enable`
- `IP:Port (possible C2)` — `64.89.161[.]96:55487`

_`cc87390d87be2b8377ffe32df42d30c56b46c0293ae7a126f466140ad2c2577f` (cc87390d87be2b8377ffe32d...)_
- `Download via wget` — `wget`
- `Download via curl` — `curl`
- `Execution from /tmp` — `/tmp/bot`
- `chmod +x (make executable)` — `chmod +x`
- `Cron persistence` — `crontab`
- `RC script persistence` — `/etc/rc.`
- `Systemd persistence` — `systemctl enable`
- `IP:Port (possible C2)` — `64.89.161[.]96:55487`

_`cd9655a77201f73e69953ec5b53f898de41983c1b4dcedd0c431955b9c20b241` (cd9655a77201f73e69953ec5...)_
- `Download via wget` — `wget`
- `Download via curl` — `curl`
- `Execution from /tmp` — `/tmp/bot`
- `chmod +x (make executable)` — `chmod +x`
- `Cron persistence` — `crontab`
- `RC script persistence` — `/etc/rc.`
- `Systemd persistence` — `systemctl enable`
- `IP:Port (possible C2)` — `64.89.160[.]222:55487`

_`d46555af1173d22f07c37ef9c1e0e74fd68db022f2b6fb3ab5388d2c5bc6a98e` (d46555af1173d22f07c37ef9...)_
- `Execution from /tmp` — `/tmp/clean_crontab`
- `Base64 decode (obfuscation)` — `base64 -d`
- `Cron persistence` — `crontab`

_`d58ed4e7cf9ab3181cb59e18050cd9d4c41b334f0f07be08abe5bafed5c04069` (d58ed4e7cf9ab3181cb59e18...)_
- `Download via wget` — `wget`
- `Download via curl` — `curl`
- `Execution from /tmp` — `/tmp/bot`
- `chmod +x (make executable)` — `chmod +x`
- `Cron persistence` — `crontab`
- `RC script persistence` — `/etc/rc.`
- `Systemd persistence` — `systemctl enable`
- `IP:Port (possible C2)` — `64.89.161[.]96:55487`

_`d59a4194ec66b508697d67d71b69f74f590e8a8bb346507075b3ded56854a374` (d59a4194ec66b508697d67d7...)_
- `Download via wget` — `wget`
- `Download via curl` — `curl`
- `Execution from /tmp` — `/tmp/bot`
- `chmod +x (make executable)` — `chmod +x`
- `Cron persistence` — `crontab`
- `RC script persistence` — `/etc/rc.`
- `Systemd persistence` — `systemctl enable`
- `IP:Port (possible C2)` — `64.89.161[.]96:55487`

_`d6f225d1c58a1ea7b4ee54afe26607b8f5d93c5ee3092e5ea4271ac7cc606890` (d6f225d1c58a1ea7b4ee54af...)_
- `Download via wget` — `wget`
- `Download via curl` — `curl`
- `Execution from /tmp` — `/tmp/bot`
- `chmod +x (make executable)` — `chmod +x`
- `Cron persistence` — `crontab`
- `RC script persistence` — `/etc/rc.`
- `Systemd persistence` — `systemctl enable`
- `IP:Port (possible C2)` — `64.89.160[.]222:55487`

_`daeb4dddaefa21f1e952b3a3e606f91d7c95955db3458730d30a0a218d005246` (daeb4dddaefa21f1e952b3a3...)_
- `Download via wget` — `wget`
- `Download via curl` — `curl`
- `Execution from /tmp` — `/tmp/bot`
- `chmod +x (make executable)` — `chmod +x`
- `Cron persistence` — `crontab`
- `RC script persistence` — `/etc/rc.`
- `Systemd persistence` — `systemctl enable`
- `IP:Port (possible C2)` — `64.89.161[.]96:55487`

_`dc1d50597225317d5a9f93841f59c6f03ace0fbe217a23246c2e8be4841e49b8` (dc1d50597225317d5a9f9384...)_
- `Download via wget` — `wget`
- `Download via curl` — `curl`
- `Download via TFTP` — `tftp`
- `chmod +x (make executable)` — `chmod +x`
- `IP:Port (possible C2)` — `168.220.248[.]106:9087`

_`dcac02c71bd67e7ce708e2fad709059b817ebdde9796542ef16855de5c7b9a41` (dcac02c71bd67e7ce708e2fa...)_
- `Download via wget` — `wget`
- `Download via curl` — `curl`
- `Execution from /tmp` — `/tmp/bot`
- `chmod +x (make executable)` — `chmod +x`
- `Cron persistence` — `crontab`
- `RC script persistence` — `/etc/rc.`
- `Systemd persistence` — `systemctl enable`
- `IP:Port (possible C2)` — `64.89.160[.]222:55487`

_`e096bf51ba4bb7e4791166f7a35befb5a74b9ed2794f80ef7b913c6f16f7bd41` (e096bf51ba4bb7e4791166f7...)_
- `Download via wget` — `wget`
- `Download via curl` — `curl`
- `chmod +x (make executable)` — `chmod +x`

_`e0e21cf140a749c8b5a192067c7d57bec0ca935c5cfbd600bc4e8f6dbb2416a9` (e0e21cf140a749c8b5a19206...)_
- `Download via wget` — `wget`
- `Download via curl` — `curl`
- `Execution from /tmp` — `/tmp/bot`
- `chmod +x (make executable)` — `chmod +x`
- `Cron persistence` — `crontab`
- `RC script persistence` — `/etc/rc.`
- `Systemd persistence` — `systemctl enable`
- `IP:Port (possible C2)` — `64.89.161[.]96:55487`

_`e27e963b2b49cc758ddd65456d335d0183ca9ddc54349494d6a9f49d7c0603f4` (e27e963b2b49cc758ddd6545...)_
- `Download via wget` — `wget`
- `Download via curl` — `curl`
- `Download via TFTP` — `tftp`
- `chmod +x (make executable)` — `chmod +x`
- `Cron persistence` — `crontab`
- `IP:Port (possible C2)` — `255.255.255[.]255:1900`
- `Crypto miner binary` — `xmrig`

_`e479462010c2514b9fa8513bbd3d515fe665d58d6514f7e78411131ff3090ed9` (e479462010c2514b9fa8513b...)_
- `Download via wget` — `wget`
- `Download via curl` — `curl`
- `Execution from /tmp` — `/tmp/.sshd`
- `chmod +x (make executable)` — `chmod +x`
- `Cron persistence` — `crontab`
- `RC script persistence` — `/etc/rc.`
- `Hardware recon` — `cat /proc/cpuinfo`
- `IP:Port (possible C2)` — `91.199.133[.]133:8080`

_`e48278fbe3d856e7c8e337eb92c75044bd2c36edb467a40b19d4830d0fd47357` (e48278fbe3d856e7c8e337eb...)_
- `Download via wget` — `wget`
- `Download via curl` — `curl`
- `Download via TFTP` — `tftp`
- `Hardware recon` — `cat /proc/cpuinfo`

_`e59869b224e3485f299c1ce89d76b16c0d0f918e1b631777f91258a1c0a3a8af` (e59869b224e3485f299c1ce8...)_
- `Download via wget` — `wget`
- `Download via curl` — `curl`
- `RC script persistence` — `/etc/rc.`
- `IP:Port (possible C2)` — `143.203.219[.]50:87`

_`e60956d9926d18dad03ca3fdf71dfe8e1ac47300c8fe12a4248354c60fbfba66` (e60956d9926d18dad03ca3fd...)_
- `Download via wget` — `wget`
- `Download via curl` — `curl`
- `Download via TFTP` — `tftp`
- `Netcat listener/exec` — `nc -e`
- `chmod +x (make executable)` — `chmod +x`
- `Cron persistence` — `crontab`

_`e7ffadca7485550fa00a049f12f3e7e957f7fc19dae3229927af7cc39b13ba46` (e7ffadca7485550fa00a049f...)_
- `Download via wget` — `wget`
- `Download via curl` — `curl`
- `Download via TFTP` — `tftp`
- `Download via ftpget` — `ftpget`
- `Execution from /tmp` — `/tmp/condi`
- `IP:Port (possible C2)` — `255.255.255[.]255:1900`

_`ec69d3e0d4d9e797c2942cd2aa177b269db94edf5bd104d7a8eb2ecc73029b4c` (ec69d3e0d4d9e797c2942cd2...)_
- `Download via wget` — `wget`
- `Download via curl` — `curl`
- `Download via TFTP` — `tftp`
- `chmod +x (make executable)` — `chmod +x`
- `Cron persistence` — `crontab`
- `IP:Port (possible C2)` — `255.255.255[.]255:1900`
- `Crypto miner binary` — `xmrig`

_`eff4cbad70d1a0cbf9c296ebb2ea16e25cf52cb961b278501081bd6a376f1652` (eff4cbad70d1a0cbf9c296eb...)_
- `Download via wget` — `wget`
- `Download via curl` — `curl`
- `Execution from /tmp` — `/tmp/bot`
- `chmod +x (make executable)` — `chmod +x`
- `Cron persistence` — `crontab`
- `RC script persistence` — `/etc/rc.`
- `Systemd persistence` — `systemctl enable`
- `IP:Port (possible C2)` — `64.89.161[.]96:55487`

_`f29c23e3ce0a393d9cd5927b4873e8b9a4a8800e4a1270abfd8f279ae4041729` (f29c23e3ce0a393d9cd5927b...)_
- `Download via wget` — `wget`
- `Download via curl` — `curl`
- `chmod +x (make executable)` — `chmod +x`

_`fab1754a61b7e16bb69883e2956615c2de9ec8b88fb265532ab71a5c8eedf4c4` (fab1754a61b7e16bb69883e2...)_
- `Download via wget` — `wget`
- `Download via curl` — `curl`
- `Execution from /tmp` — `/tmp/bot`
- `chmod +x (make executable)` — `chmod +x`
- `Cron persistence` — `crontab`
- `RC script persistence` — `/etc/rc.`
- `Systemd persistence` — `systemctl enable`
- `IP:Port (possible C2)` — `64.89.161[.]96:55487`

_`fd777ba283a28723e0634c7679224680b8499d438c885a755ebda8011fbf466a` (fd777ba283a28723e0634c76...)_
- `Download via wget` — `wget`
- `Download via curl` — `curl`
- `chmod +x (make executable)` — `chmod +x`

_`ff0505f010971ddaa354ff717283644d446b6ae27bd9f8ce2ff4a7ea575d3d18` (ff0505f010971ddaa354ff71...)_
- `Download via wget` — `wget`
- `Download via curl` — `curl`
- `Download via TFTP` — `tftp`
- `Download via ftpget` — `ftpget`
- `Execution from /tmp` — `/tmp/condi`
- `IP:Port (possible C2)` — `255.255.255[.]255:1900`

---

## 🌐 Top Attacker IPs by Abuse Score

| IP | Country | ISP | Abuse Score | OTX Pulses |
|---|---|---|---|---|
| `77.90.185[.]14` | GB | IIC RAIL LIMITED | **100** ⚠️ | 50 |
| `66.132.186[.]182` | US | Censys, Inc. | **100** ⚠️ | 50 |
| `77.239.124[.]130` | NL | ROCKET & MARINICA LTD | **100** ⚠️ | 50 |
| `70.32.86[.]195` | US | GoDaddy.com, LLC | **100** ⚠️ | 50 |
| `66.132.195[.]103` | US | Censys, Inc. | **100** ⚠️ | 50 |
| `166.62.41[.]96` | US | GoDaddy.com, LLC | **100** ⚠️ | 50 |
| `199.165.159[.]113` | US | The Shadowserver Foundation, Inc. | **100** ⚠️ | 50 |
| `5.255.99[.]194` | NL | The Infrastructure Group B.V. | **100** ⚠️ | 19 |
| `78.174.18[.]157` | TR | Turk Telekomunikasyon Anonim Sirketi | **100** ⚠️ | 4 |
| `223.27.25[.]5` | AU | Hostopia Australia Web Pty Ltd | **100** ⚠️ | 50 |

---

## 🎯 Top TTPs Observed (MITRE ATT&CK)

| TTP ID | Count |
|---|---|
| [T1592](https://attack.mitre.org/techniques/T1592) | 120 |
| [T1078](https://attack.mitre.org/techniques/T1078) | 106 |
| [T1059.004](https://attack.mitre.org/techniques/T1059/004) | 67 |
| [T1110.001](https://attack.mitre.org/techniques/T1110/001) | 6 |
| [T1083](https://attack.mitre.org/techniques/T1083) | 5 |

---

## 🔕 False Positive Summary (27 filtered)

| Reason | Count |
|---|---|
| AbuseIPDB score 0 below threshold 25 | 11 |
| AbuseIPDB score 13 below threshold 25 | 1 |
| AbuseIPDB score 15 below threshold 25 | 1 |
| AbuseIPDB score 19 below threshold 25 | 1 |
| AbuseIPDB score 20 below threshold 25 | 1 |
| AbuseIPDB score 24 below threshold 25 | 1 |
| AbuseIPDB score 4 below threshold 25 | 1 |
| AbuseIPDB score 5 below threshold 25 | 1 |
| Mass-scanner pattern: no commands, no downloads, ≤2 login attempts | 9 |

> FP threshold: AbuseIPDB score < 25. Known scanner ISPs auto-filtered.

---

## ⚙️ Pipeline Health

| Tool | Role | Status |
|---|---|---|
| Tool 05  | Network Monitor (port 2222) | ✅ HEALTHY |
| Tool 26  | Incident Timeline Generator | ✅ 200 cases |
| Tool 34  | Credential Extractor        | ✅ 1422 attempts |
| Tool 35  | SSH Fingerprint Aggregator  | ✅ 22 fingerprints |
| Tool 36  | Command Clustering          | ✅ 84 clusters |
| Tool 27  | Threat Intel Feeder         | ✅ 100 IPs enriched |
| Tool 29  | False Positive Tracker      | ✅ 27 filtered (13.5%) |
| Tool 30  | Metric Exporter             | ✅ stats.json written |
| Tool 30b | ASN Clustering              | ✅ 54 ASNs |
| Tool 31  | Malware Analyzer            | ✅ 844 files |
| Tool 33  | YARA Classifier             | ✅ 366 classified |
| Tool 28  | SOC Handover Report         | ✅ This report (v2.2) |

> **Report grouping:** 103 priority case(s) shown individually · 68 recon entry/entries in table (2 group(s) consolidating 4 session(s)).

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
_Report time: 2026-12-15T09:11:06Z_
