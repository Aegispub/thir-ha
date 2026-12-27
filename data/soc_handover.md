# 🛡 THIR · SOC Shift Handover Report

| Field | Value |
|---|---|
| **Report Date** | 2026-12-27 |
| **Generated At** | 2026-12-27T03:16:34Z |
| **Shift Time** | 03:16 UTC |
| **Honeypot Status** | ✅ HEALTHY |
| **Source** | Cowrie SSH Honeypot · Oracle Cloud HA · Port 2222 |

---

## 📊 Executive Summary

| Metric | Value |
|---|---|
| Total Sessions Captured | **126** |
| Confirmed Threats | **121** |
| False Positives Filtered | **5** (4.0%) |
| Unique Attacker IPs | **74** |
| Countries of Origin | **29** |
| High Severity Cases | **98** |
| Medium Severity Cases | **0** |
| Low Severity Cases | **28** |
| Malware Samples Analyzed | **9** HIGH · **26** MED · 0 empty upload attempt(s) |

---

## 🔑 Credential Intelligence

| Metric | Value |
|---|---|
| Total Auth Attempts | **317** |
| Unique Credential Pairs | **285** |
| Unique Usernames | **105** |
| Unique Passwords | **237** |
| Successful Auth Pairs | **296** |

**Top Usernames:**

| Username | Attempts |
|---|---|
| `root` | 50 |
| `ubuntu` | 41 |
| `admin` | 27 |
| `test` | 6 |
| `erp` | 5 |

**Top Passwords:**

| Password | Attempts |
|---|---|
| `123456` | 25 |
| `` | 11 |
| `admin` | 7 |
| `vivo12345` | 6 |
| `123` | 6 |

**Top Credential Pairs:**

| Username | Password | Attempts |
|---|---|---|
| `admin` | `vivo12345` | 6 |
| `admin` | `admin` | 5 |
| `root` | `root` | 4 |
| `test` | `test` | 4 |
| `admin` | `Admin@1234` | 4 |

**⚠️ Successful Auth Pairs (Priority — cross-reference with IR cases):**

| Username | Password | Source IP | Timestamp |
|---|---|---|---|
| `root` | `pass` | `2.57.122.150` | 2026-12-27T00:00:32 |
| `root` | `passw0rd` | `2.57.122.150` | 2026-12-27T00:02:11 |
| `user9` | `user9` | `10.0.0.73` | 2026-12-27T00:03:09 |
| `user9` | `mr1Prgy51Wxg` | `10.0.0.73` | 2026-12-27T00:03:09 |
| `root` | `password` | `2.57.122.150` | 2026-12-27T00:03:48 |
| `ubuntu` | `!Op123456789` | `93.123.109.183` | 2026-12-27T00:04:39 |
| `root` | `password1` | `2.57.122.150` | 2026-12-27T00:05:23 |
| `root` | `1` | `92.118.39.63` | 2026-12-27T00:06:05 |
| `root` | `qwerty` | `2.57.122.150` | 2026-12-27T00:06:55 |
| `root` | `r00t` | `2.57.122.150` | 2026-12-27T00:08:28 |
| `root` | `b'\xff\xfd\x01'` | `187.13.207.54` | 2026-12-27T00:09:20 |
| `root` | `root!@#` | `2.57.122.150` | 2026-12-27T00:11:31 |
| `ubuntu` | `!QAZ1qaz` | `93.123.109.183` | 2026-12-27T00:12:37 |
| `root` | `root#123` | `2.57.122.150` | 2026-12-27T00:13:03 |
| `root` | `root0000` | `2.57.122.150` | 2026-12-27T00:14:36 |
| `root` | `root1111` | `2.57.122.150` | 2026-12-27T00:16:12 |
| `testuser` | `Testuser@123` | `10.0.0.73` | 2026-12-27T00:16:39 |
| `testuser` | `MHU8m237dYZd` | `10.0.0.73` | 2026-12-27T00:16:41 |
| `root` | `root123` | `2.57.122.150` | 2026-12-27T00:17:47 |
| `root` | `root1234` | `2.57.122.150` | 2026-12-27T00:19:23 |
_… 276 more successful pair(s) in credentials.json_

---

## 🖥 SSH Fingerprint Intelligence

| Metric | Value |
|---|---|
| Total Sessions Parsed | **126** |
| Sessions with Fingerprint | **13** |
| Unique HASSH Fingerprints | **13** |

**Client Family Distribution:**

| Client Family | Sessions |
|---|---|
| Go SSH scanner | 55 |
| OpenSSH | 39 |
| Unknown | 4 |
| libssh | 2 |
| Paramiko (Python) | 1 |

**⚠️ Botnet/Scanner KEX Signatures Detected:**

| HASSH | Signature | Sessions | IPs |
|---|---|---|---|
| `2ec37a7cc8da...` | Mirai/variant | 40 | 2 |
| `f02b0c462905...` | libssh-based | 37 | 37 |
| `16443846184e...` | Generic scanner | 6 | 2 |
| `7d01d047ace6...` | Mirai/variant | 5 | 3 |
| `44ac1859818d...` | Mirai/variant | 2 | 2 |

**Top Fingerprints:**

| HASSH | Client | Sessions | IPs | Botnet Sig |
|---|---|---|---|---|
| `2ec37a7cc8da...` | Go SSH scanner | 40 | 2 | Mirai/variant |
| `f02b0c462905...` | OpenSSH | 37 | 37 | libssh-based |
| `16443846184e...` | Go SSH scanner | 6 | 2 | Generic scanner |
| `7d01d047ace6...` | Go SSH scanner | 5 | 3 | Mirai/variant |
| `95420f9d932d...` | Unknown | 3 | 3 | — |
| `44ac1859818d...` | libssh | 2 | 2 | Mirai/variant |
| `084386fa7ae5...` | Go SSH scanner | 2 | 2 | Mirai/variant |
| `9052c4ab4164...` | OpenSSH | 1 | 1 | Mirai/variant |

---

## ⚔️ Attack Campaign Intelligence

| Metric | Value |
|---|---|
| Total Command Clusters | **48** |
| Campaign Clusters | **1** |
| Highest Severity | **HIGH** |

**Active Campaigns:**

| Campaign | Severity | Sessions | IPs | TTPs |
|---|---|---|---|---|
| **Mirai/IoT Botnet** | 🔴 HIGH | 1 | 1 | `T1082, T1592, T1105, T1059.004` |

**🔴 HIGH · Mirai/IoT Botnet**

> Mirai-family IoT botnet. Executes busybox payloads for DDoS bot recruitment.

Representative commands:
```
enable
```
```
system
```
```
shell
```
```
sh
```
```
cat /proc/mounts; /bin/busybox BXMTZ
```
Source IPs: `218.154.181.147`

---

## 🌐 ASN Cluster Intelligence

| Metric | Value |
|---|---|
| Total IPs Analysed | **74** |
| Unique ASNs | **43** |
| High-Risk ASNs | **36** |
| Anon Infrastructure ASNs | **0** |

**Top Attack ASNs:**

| ASN | Provider | IPs | Risk |
|---|---|---|---|
| `AS0` |  | 18 | HIGH |
| `AS45102` | Alibaba (US) Technology Co., Ltd. | 5 | HIGH |
| `AS14061` | DigitalOcean, LLC | 4 | HIGH |
| `AS8075` | Microsoft Corporation | 3 | HIGH |
| `AS209605` | UAB Host Baltic | 3 | HIGH |
| `AS37963` | Hangzhou Alibaba Advertising Co.,Ltd. | 2 | HIGH |
| `AS4766` | Korea Telecom | 2 | HIGH |
| `AS45090` | Shenzhen Tencent Computer Systems Company Limited | 2 | HIGH |

---

---

## 🚨 Priority Cases — Immediate Attention (98)

> Cases with auth success, command execution, or file downloads.
> Each requires individual review. Never grouped.

### 🔴 HIGH · IR-92a84f6dc4c8

| Field | Detail |
|---|---|
| **Source IP** | `2.57.122[.]150` |
| **First Seen** | 2026-12-27 00:00 |
| **Last Seen** | 2026-12-27 00:00 |
| **Session Duration** | 11s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_7a83f52a3bea53c45d90e81876992f17_small_control'"'"' '"'"'check_7a83f52a3bea53c45d90e81876992f17'"'"'', printf '\n%s|%s\n' 'check_7a83f52a3bea53c45d90e81876992f17_small_control' 'check_7a83f52a3bea53c45d90e81876992f17', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_7a83f52a3bea53c45d90e81876992f17_small_math'"'"' "$((457*330+33))"', (457*330+33, printf '\n%s|%s\n' 'check_7a83f52a3bea53c45d90e81876992f17_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-27 00:00:29` | `cowrie.session.connect` |
| `2026-12-27 00:00:29` | `cowrie.client.version` |
| `2026-12-27 00:00:30` | `cowrie.client.kex` |
| `2026-12-27 00:00:32` | `cowrie.login.success` |
| `2026-12-27 00:00:34` | `cowrie.client.size` |
| `2026-12-27 00:00:34` | `cowrie.session.params` |
| `2026-12-27 00:00:35` | `cowrie.command.input` |
| `2026-12-27 00:00:35` | `cowrie.command.input` |
| `2026-12-27 00:00:35` | `cowrie.command.input` |
| `2026-12-27 00:00:35` | `cowrie.command.input` |
| `2026-12-27 00:00:35` | `cowrie.command.input` |
| `2026-12-27 00:00:35` | `cowrie.command.input` |
| `2026-12-27 00:00:35` | `cowrie.command.input` |
| `2026-12-27 00:00:35` | `cowrie.command.input` |
| `2026-12-27 00:00:35` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `2.57.122[.]150` to AbuseIPDB if not already reported
- [ ] Block `2.57.122[.]150` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-6c0e6c09c849

| Field | Detail |
|---|---|
| **Source IP** | `2.57.122[.]150` |
| **First Seen** | 2026-12-27 00:02 |
| **Last Seen** | 2026-12-27 00:02 |
| **Session Duration** | 6s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_84c4e6a84fde63a177bb2d0bb71f1081_small_control'"'"' '"'"'check_84c4e6a84fde63a177bb2d0bb71f1081'"'"'', printf '\n%s|%s\n' 'check_84c4e6a84fde63a177bb2d0bb71f1081_small_control' 'check_84c4e6a84fde63a177bb2d0bb71f1081', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_84c4e6a84fde63a177bb2d0bb71f1081_small_math'"'"' "$((91*580+39))"', (91*580+39, printf '\n%s|%s\n' 'check_84c4e6a84fde63a177bb2d0bb71f1081_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-27 00:02:10` | `cowrie.session.connect` |
| `2026-12-27 00:02:10` | `cowrie.client.version` |
| `2026-12-27 00:02:10` | `cowrie.client.kex` |
| `2026-12-27 00:02:11` | `cowrie.login.success` |
| `2026-12-27 00:02:12` | `cowrie.client.size` |
| `2026-12-27 00:02:13` | `cowrie.session.params` |
| `2026-12-27 00:02:13` | `cowrie.command.input` |
| `2026-12-27 00:02:13` | `cowrie.command.input` |
| `2026-12-27 00:02:13` | `cowrie.command.input` |
| `2026-12-27 00:02:13` | `cowrie.command.input` |
| `2026-12-27 00:02:13` | `cowrie.command.input` |
| `2026-12-27 00:02:13` | `cowrie.command.input` |
| `2026-12-27 00:02:13` | `cowrie.command.input` |
| `2026-12-27 00:02:13` | `cowrie.command.input` |
| `2026-12-27 00:02:13` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `2.57.122[.]150` to AbuseIPDB if not already reported
- [ ] Block `2.57.122[.]150` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-319f93044111

| Field | Detail |
|---|---|
| **Source IP** | `2.57.122[.]150` |
| **First Seen** | 2026-12-27 00:03 |
| **Last Seen** | 2026-12-27 00:03 |
| **Session Duration** | 7s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_6c672a6af2378560d3461ba9608c8776_small_control'"'"' '"'"'check_6c672a6af2378560d3461ba9608c8776'"'"'', printf '\n%s|%s\n' 'check_6c672a6af2378560d3461ba9608c8776_small_control' 'check_6c672a6af2378560d3461ba9608c8776', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_6c672a6af2378560d3461ba9608c8776_small_math'"'"' "$((833*949+10))"', (833*949+10, printf '\n%s|%s\n' 'check_6c672a6af2378560d3461ba9608c8776_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-27 00:03:46` | `cowrie.session.connect` |
| `2026-12-27 00:03:46` | `cowrie.client.version` |
| `2026-12-27 00:03:46` | `cowrie.client.kex` |
| `2026-12-27 00:03:48` | `cowrie.login.success` |
| `2026-12-27 00:03:49` | `cowrie.client.size` |
| `2026-12-27 00:03:50` | `cowrie.session.params` |
| `2026-12-27 00:03:50` | `cowrie.command.input` |
| `2026-12-27 00:03:50` | `cowrie.command.input` |
| `2026-12-27 00:03:50` | `cowrie.command.input` |
| `2026-12-27 00:03:50` | `cowrie.command.input` |
| `2026-12-27 00:03:50` | `cowrie.command.input` |
| `2026-12-27 00:03:51` | `cowrie.command.input` |
| `2026-12-27 00:03:51` | `cowrie.command.input` |
| `2026-12-27 00:03:51` | `cowrie.command.input` |
| `2026-12-27 00:03:51` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `2.57.122[.]150` to AbuseIPDB if not already reported
- [ ] Block `2.57.122[.]150` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-4cf472879e78

| Field | Detail |
|---|---|
| **Source IP** | `93.123.109[.]183` |
| **First Seen** | 2026-12-27 00:04 |
| **Last Seen** | 2026-12-27 00:04 |
| **Session Duration** | 2s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `/bin/./uname -s -v -n -r -m` |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-27 00:04:38` | `cowrie.session.connect` |
| `2026-12-27 00:04:38` | `cowrie.client.version` |
| `2026-12-27 00:04:38` | `cowrie.client.kex` |
| `2026-12-27 00:04:39` | `cowrie.login.success` |
| `2026-12-27 00:04:40` | `cowrie.session.params` |
| `2026-12-27 00:04:40` | `cowrie.command.input` |
| `2026-12-27 00:04:41` | `cowrie.log.closed` |
| `2026-12-27 00:04:41` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `93.123.109[.]183` to AbuseIPDB if not already reported
- [ ] Block `93.123.109[.]183` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-d77a33b7092c

| Field | Detail |
|---|---|
| **Source IP** | `2.57.122[.]150` |
| **First Seen** | 2026-12-27 00:05 |
| **Last Seen** | 2026-12-27 00:05 |
| **Session Duration** | 7s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_5ea42f2ce215953baa9f1e23114685e6_small_control'"'"' '"'"'check_5ea42f2ce215953baa9f1e23114685e6'"'"'', printf '\n%s|%s\n' 'check_5ea42f2ce215953baa9f1e23114685e6_small_control' 'check_5ea42f2ce215953baa9f1e23114685e6', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_5ea42f2ce215953baa9f1e23114685e6_small_math'"'"' "$((301*185+76))"', (301*185+76, printf '\n%s|%s\n' 'check_5ea42f2ce215953baa9f1e23114685e6_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-27 00:05:20` | `cowrie.session.connect` |
| `2026-12-27 00:05:20` | `cowrie.client.version` |
| `2026-12-27 00:05:20` | `cowrie.client.kex` |
| `2026-12-27 00:05:23` | `cowrie.login.success` |
| `2026-12-27 00:05:24` | `cowrie.client.size` |
| `2026-12-27 00:05:25` | `cowrie.session.params` |
| `2026-12-27 00:05:25` | `cowrie.command.input` |
| `2026-12-27 00:05:25` | `cowrie.command.input` |
| `2026-12-27 00:05:25` | `cowrie.command.input` |
| `2026-12-27 00:05:25` | `cowrie.command.input` |
| `2026-12-27 00:05:25` | `cowrie.command.input` |
| `2026-12-27 00:05:25` | `cowrie.command.input` |
| `2026-12-27 00:05:25` | `cowrie.command.input` |
| `2026-12-27 00:05:25` | `cowrie.command.input` |
| `2026-12-27 00:05:25` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `2.57.122[.]150` to AbuseIPDB if not already reported
- [ ] Block `2.57.122[.]150` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-fa0c3d414bfc

| Field | Detail |
|---|---|
| **Source IP** | `92.118.39[.]63` |
| **First Seen** | 2026-12-27 00:05 |
| **Last Seen** | 2026-12-27 00:06 |
| **Session Duration** | 9s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-27 00:05:58` | `cowrie.session.connect` |
| `2026-12-27 00:05:59` | `cowrie.client.version` |
| `2026-12-27 00:05:59` | `cowrie.client.kex` |
| `2026-12-27 00:06:05` | `cowrie.login.success` |
| `2026-12-27 00:06:08` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `92.118.39[.]63` to AbuseIPDB if not already reported
- [ ] Block `92.118.39[.]63` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-6104518bc288

| Field | Detail |
|---|---|
| **Source IP** | `2.57.122[.]150` |
| **First Seen** | 2026-12-27 00:06 |
| **Last Seen** | 2026-12-27 00:07 |
| **Session Duration** | 9s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_bcc596b70a2b74daae74ec5f7bf229d7_small_control'"'"' '"'"'check_bcc596b70a2b74daae74ec5f7bf229d7'"'"'', printf '\n%s|%s\n' 'check_bcc596b70a2b74daae74ec5f7bf229d7_small_control' 'check_bcc596b70a2b74daae74ec5f7bf229d7', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_bcc596b70a2b74daae74ec5f7bf229d7_small_math'"'"' "$((470*926+20))"', (470*926+20, printf '\n%s|%s\n' 'check_bcc596b70a2b74daae74ec5f7bf229d7_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-27 00:06:52` | `cowrie.session.connect` |
| `2026-12-27 00:06:52` | `cowrie.client.version` |
| `2026-12-27 00:06:52` | `cowrie.client.kex` |
| `2026-12-27 00:06:55` | `cowrie.login.success` |
| `2026-12-27 00:06:56` | `cowrie.client.size` |
| `2026-12-27 00:06:57` | `cowrie.session.params` |
| `2026-12-27 00:06:58` | `cowrie.command.input` |
| `2026-12-27 00:06:58` | `cowrie.command.input` |
| `2026-12-27 00:06:58` | `cowrie.command.input` |
| `2026-12-27 00:06:58` | `cowrie.command.input` |
| `2026-12-27 00:06:58` | `cowrie.command.input` |
| `2026-12-27 00:06:58` | `cowrie.command.input` |
| `2026-12-27 00:06:58` | `cowrie.command.input` |
| `2026-12-27 00:06:58` | `cowrie.command.input` |
| `2026-12-27 00:06:58` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `2.57.122[.]150` to AbuseIPDB if not already reported
- [ ] Block `2.57.122[.]150` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-2a2e2617306d

| Field | Detail |
|---|---|
| **Source IP** | `2.57.122[.]150` |
| **First Seen** | 2026-12-27 00:08 |
| **Last Seen** | 2026-12-27 00:08 |
| **Session Duration** | 8s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_2bedae1f8509d01c1e0b2a7f7f1a85f1_small_control'"'"' '"'"'check_2bedae1f8509d01c1e0b2a7f7f1a85f1'"'"'', printf '\n%s|%s\n' 'check_2bedae1f8509d01c1e0b2a7f7f1a85f1_small_control' 'check_2bedae1f8509d01c1e0b2a7f7f1a85f1', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_2bedae1f8509d01c1e0b2a7f7f1a85f1_small_math'"'"' "$((279*972+91))"', (279*972+91, printf '\n%s|%s\n' 'check_2bedae1f8509d01c1e0b2a7f7f1a85f1_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-27 00:08:25` | `cowrie.session.connect` |
| `2026-12-27 00:08:25` | `cowrie.client.version` |
| `2026-12-27 00:08:25` | `cowrie.client.kex` |
| `2026-12-27 00:08:28` | `cowrie.login.success` |
| `2026-12-27 00:08:29` | `cowrie.client.size` |
| `2026-12-27 00:08:30` | `cowrie.session.params` |
| `2026-12-27 00:08:30` | `cowrie.command.input` |
| `2026-12-27 00:08:30` | `cowrie.command.input` |
| `2026-12-27 00:08:30` | `cowrie.command.input` |
| `2026-12-27 00:08:30` | `cowrie.command.input` |
| `2026-12-27 00:08:30` | `cowrie.command.input` |
| `2026-12-27 00:08:30` | `cowrie.command.input` |
| `2026-12-27 00:08:30` | `cowrie.command.input` |
| `2026-12-27 00:08:30` | `cowrie.command.input` |
| `2026-12-27 00:08:30` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `2.57.122[.]150` to AbuseIPDB if not already reported
- [ ] Block `2.57.122[.]150` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-fb1fac2c715d

| Field | Detail |
|---|---|
| **Source IP** | `187.13.207[.]54` |
| **First Seen** | 2026-12-27 00:09 |
| **Last Seen** | 2026-12-27 00:09 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `echo __FS_1798330162887672500__, cat /etc/os-release 2>/dev/null, cat /etc/issue 2>/dev/null, uname -a 2>/dev/null` |
| **TTPs (MITRE)** | T1078 · T1083 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-27 00:09:20` | `cowrie.session.connect` |
| `2026-12-27 00:09:20` | `cowrie.login.success` |
| `2026-12-27 00:09:21` | `cowrie.session.params` |
| `2026-12-27 00:09:21` | `cowrie.command.input` |
| `2026-12-27 00:09:24` | `cowrie.command.input` |
| `2026-12-27 00:09:24` | `cowrie.command.input` |
| `2026-12-27 00:09:24` | `cowrie.command.input` |
| `2026-12-27 00:09:24` | `cowrie.log.closed` |
| `2026-12-27 00:09:24` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `187.13.207[.]54` to AbuseIPDB if not already reported
- [ ] Block `187.13.207[.]54` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-ba0c52a15d00

| Field | Detail |
|---|---|
| **Source IP** | `2.57.122[.]150` |
| **First Seen** | 2026-12-27 00:11 |
| **Last Seen** | 2026-12-27 00:11 |
| **Session Duration** | 8s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_c9cf026d5d3a6f6ec5bfe8a97eafffa4_small_control'"'"' '"'"'check_c9cf026d5d3a6f6ec5bfe8a97eafffa4'"'"'', printf '\n%s|%s\n' 'check_c9cf026d5d3a6f6ec5bfe8a97eafffa4_small_control' 'check_c9cf026d5d3a6f6ec5bfe8a97eafffa4', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_c9cf026d5d3a6f6ec5bfe8a97eafffa4_small_math'"'"' "$((817*622+60))"', (817*622+60, printf '\n%s|%s\n' 'check_c9cf026d5d3a6f6ec5bfe8a97eafffa4_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-27 00:11:28` | `cowrie.session.connect` |
| `2026-12-27 00:11:29` | `cowrie.client.version` |
| `2026-12-27 00:11:29` | `cowrie.client.kex` |
| `2026-12-27 00:11:31` | `cowrie.login.success` |
| `2026-12-27 00:11:33` | `cowrie.client.size` |
| `2026-12-27 00:11:34` | `cowrie.session.params` |
| `2026-12-27 00:11:34` | `cowrie.command.input` |
| `2026-12-27 00:11:34` | `cowrie.command.input` |
| `2026-12-27 00:11:34` | `cowrie.command.input` |
| `2026-12-27 00:11:34` | `cowrie.command.input` |
| `2026-12-27 00:11:34` | `cowrie.command.input` |
| `2026-12-27 00:11:34` | `cowrie.command.input` |
| `2026-12-27 00:11:34` | `cowrie.command.input` |
| `2026-12-27 00:11:34` | `cowrie.command.input` |
| `2026-12-27 00:11:34` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `2.57.122[.]150` to AbuseIPDB if not already reported
- [ ] Block `2.57.122[.]150` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-d3db6e30be93

| Field | Detail |
|---|---|
| **Source IP** | `2.57.122[.]150` |
| **First Seen** | 2026-12-27 00:13 |
| **Last Seen** | 2026-12-27 00:13 |
| **Session Duration** | 7s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_6e73ae8906213f78a64c4c629ae8f936_small_control'"'"' '"'"'check_6e73ae8906213f78a64c4c629ae8f936'"'"'', printf '\n%s|%s\n' 'check_6e73ae8906213f78a64c4c629ae8f936_small_control' 'check_6e73ae8906213f78a64c4c629ae8f936', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_6e73ae8906213f78a64c4c629ae8f936_small_math'"'"' "$((360*87+49))"', (360*87+49, printf '\n%s|%s\n' 'check_6e73ae8906213f78a64c4c629ae8f936_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-27 00:13:01` | `cowrie.session.connect` |
| `2026-12-27 00:13:01` | `cowrie.client.version` |
| `2026-12-27 00:13:01` | `cowrie.client.kex` |
| `2026-12-27 00:13:03` | `cowrie.login.success` |
| `2026-12-27 00:13:05` | `cowrie.client.size` |
| `2026-12-27 00:13:06` | `cowrie.session.params` |
| `2026-12-27 00:13:06` | `cowrie.command.input` |
| `2026-12-27 00:13:06` | `cowrie.command.input` |
| `2026-12-27 00:13:06` | `cowrie.command.input` |
| `2026-12-27 00:13:06` | `cowrie.command.input` |
| `2026-12-27 00:13:06` | `cowrie.command.input` |
| `2026-12-27 00:13:06` | `cowrie.command.input` |
| `2026-12-27 00:13:06` | `cowrie.command.input` |
| `2026-12-27 00:13:06` | `cowrie.command.input` |
| `2026-12-27 00:13:06` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `2.57.122[.]150` to AbuseIPDB if not already reported
- [ ] Block `2.57.122[.]150` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-c070e5217205

| Field | Detail |
|---|---|
| **Source IP** | `2.57.122[.]150` |
| **First Seen** | 2026-12-27 00:14 |
| **Last Seen** | 2026-12-27 00:14 |
| **Session Duration** | 7s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_42a45fb33bb2bda769b20aeccc474006_small_control'"'"' '"'"'check_42a45fb33bb2bda769b20aeccc474006'"'"'', printf '\n%s|%s\n' 'check_42a45fb33bb2bda769b20aeccc474006_small_control' 'check_42a45fb33bb2bda769b20aeccc474006', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_42a45fb33bb2bda769b20aeccc474006_small_math'"'"' "$((112*716+86))"', (112*716+86, printf '\n%s|%s\n' 'check_42a45fb33bb2bda769b20aeccc474006_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-27 00:14:33` | `cowrie.session.connect` |
| `2026-12-27 00:14:34` | `cowrie.client.version` |
| `2026-12-27 00:14:34` | `cowrie.client.kex` |
| `2026-12-27 00:14:36` | `cowrie.login.success` |
| `2026-12-27 00:14:38` | `cowrie.client.size` |
| `2026-12-27 00:14:38` | `cowrie.session.params` |
| `2026-12-27 00:14:39` | `cowrie.command.input` |
| `2026-12-27 00:14:39` | `cowrie.command.input` |
| `2026-12-27 00:14:39` | `cowrie.command.input` |
| `2026-12-27 00:14:39` | `cowrie.command.input` |
| `2026-12-27 00:14:39` | `cowrie.command.input` |
| `2026-12-27 00:14:39` | `cowrie.command.input` |
| `2026-12-27 00:14:39` | `cowrie.command.input` |
| `2026-12-27 00:14:39` | `cowrie.command.input` |
| `2026-12-27 00:14:39` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `2.57.122[.]150` to AbuseIPDB if not already reported
- [ ] Block `2.57.122[.]150` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-e3ad2340afff

| Field | Detail |
|---|---|
| **Source IP** | `2.57.122[.]150` |
| **First Seen** | 2026-12-27 00:16 |
| **Last Seen** | 2026-12-27 00:16 |
| **Session Duration** | 7s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_c51229bacce0971d2abe3f96a7e23a2d_small_control'"'"' '"'"'check_c51229bacce0971d2abe3f96a7e23a2d'"'"'', printf '\n%s|%s\n' 'check_c51229bacce0971d2abe3f96a7e23a2d_small_control' 'check_c51229bacce0971d2abe3f96a7e23a2d', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_c51229bacce0971d2abe3f96a7e23a2d_small_math'"'"' "$((601*773+11))"', (601*773+11, printf '\n%s|%s\n' 'check_c51229bacce0971d2abe3f96a7e23a2d_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-27 00:16:09` | `cowrie.session.connect` |
| `2026-12-27 00:16:09` | `cowrie.client.version` |
| `2026-12-27 00:16:09` | `cowrie.client.kex` |
| `2026-12-27 00:16:12` | `cowrie.login.success` |
| `2026-12-27 00:16:13` | `cowrie.client.size` |
| `2026-12-27 00:16:14` | `cowrie.session.params` |
| `2026-12-27 00:16:14` | `cowrie.command.input` |
| `2026-12-27 00:16:14` | `cowrie.command.input` |
| `2026-12-27 00:16:14` | `cowrie.command.input` |
| `2026-12-27 00:16:14` | `cowrie.command.input` |
| `2026-12-27 00:16:14` | `cowrie.command.input` |
| `2026-12-27 00:16:14` | `cowrie.command.input` |
| `2026-12-27 00:16:14` | `cowrie.command.input` |
| `2026-12-27 00:16:15` | `cowrie.command.input` |
| `2026-12-27 00:16:15` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `2.57.122[.]150` to AbuseIPDB if not already reported
- [ ] Block `2.57.122[.]150` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-5f45d45b21c4

| Field | Detail |
|---|---|
| **Source IP** | `2.57.122[.]150` |
| **First Seen** | 2026-12-27 00:17 |
| **Last Seen** | 2026-12-27 00:17 |
| **Session Duration** | 7s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_2a09468a8c3f04498db237a93c97ae73_small_control'"'"' '"'"'check_2a09468a8c3f04498db237a93c97ae73'"'"'', printf '\n%s|%s\n' 'check_2a09468a8c3f04498db237a93c97ae73_small_control' 'check_2a09468a8c3f04498db237a93c97ae73', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_2a09468a8c3f04498db237a93c97ae73_small_math'"'"' "$((792*221+92))"', (792*221+92, printf '\n%s|%s\n' 'check_2a09468a8c3f04498db237a93c97ae73_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-27 00:17:45` | `cowrie.session.connect` |
| `2026-12-27 00:17:45` | `cowrie.client.version` |
| `2026-12-27 00:17:45` | `cowrie.client.kex` |
| `2026-12-27 00:17:47` | `cowrie.login.success` |
| `2026-12-27 00:17:49` | `cowrie.client.size` |
| `2026-12-27 00:17:50` | `cowrie.session.params` |
| `2026-12-27 00:17:50` | `cowrie.command.input` |
| `2026-12-27 00:17:50` | `cowrie.command.input` |
| `2026-12-27 00:17:50` | `cowrie.command.input` |
| `2026-12-27 00:17:50` | `cowrie.command.input` |
| `2026-12-27 00:17:50` | `cowrie.command.input` |
| `2026-12-27 00:17:50` | `cowrie.command.input` |
| `2026-12-27 00:17:50` | `cowrie.command.input` |
| `2026-12-27 00:17:50` | `cowrie.command.input` |
| `2026-12-27 00:17:50` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `2.57.122[.]150` to AbuseIPDB if not already reported
- [ ] Block `2.57.122[.]150` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-e9575548d110

| Field | Detail |
|---|---|
| **Source IP** | `2.57.122[.]150` |
| **First Seen** | 2026-12-27 00:19 |
| **Last Seen** | 2026-12-27 00:19 |
| **Session Duration** | 7s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_8bd288a744aad92ef4f217f6e7c9d2a2_small_control'"'"' '"'"'check_8bd288a744aad92ef4f217f6e7c9d2a2'"'"'', printf '\n%s|%s\n' 'check_8bd288a744aad92ef4f217f6e7c9d2a2_small_control' 'check_8bd288a744aad92ef4f217f6e7c9d2a2', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_8bd288a744aad92ef4f217f6e7c9d2a2_small_math'"'"' "$((900*299+2))"', (900*299+2, printf '\n%s|%s\n' 'check_8bd288a744aad92ef4f217f6e7c9d2a2_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-27 00:19:21` | `cowrie.session.connect` |
| `2026-12-27 00:19:21` | `cowrie.client.version` |
| `2026-12-27 00:19:21` | `cowrie.client.kex` |
| `2026-12-27 00:19:23` | `cowrie.login.success` |
| `2026-12-27 00:19:25` | `cowrie.client.size` |
| `2026-12-27 00:19:26` | `cowrie.session.params` |
| `2026-12-27 00:19:26` | `cowrie.command.input` |
| `2026-12-27 00:19:26` | `cowrie.command.input` |
| `2026-12-27 00:19:26` | `cowrie.command.input` |
| `2026-12-27 00:19:26` | `cowrie.command.input` |
| `2026-12-27 00:19:26` | `cowrie.command.input` |
| `2026-12-27 00:19:26` | `cowrie.command.input` |
| `2026-12-27 00:19:26` | `cowrie.command.input` |
| `2026-12-27 00:19:26` | `cowrie.command.input` |
| `2026-12-27 00:19:26` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `2.57.122[.]150` to AbuseIPDB if not already reported
- [ ] Block `2.57.122[.]150` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-c707da6818d2

| Field | Detail |
|---|---|
| **Source IP** | `2.57.122[.]150` |
| **First Seen** | 2026-12-27 00:20 |
| **Last Seen** | 2026-12-27 00:21 |
| **Session Duration** | 7s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_52718acb31008483bc868e2c467a1a98_small_control'"'"' '"'"'check_52718acb31008483bc868e2c467a1a98'"'"'', printf '\n%s|%s\n' 'check_52718acb31008483bc868e2c467a1a98_small_control' 'check_52718acb31008483bc868e2c467a1a98', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_52718acb31008483bc868e2c467a1a98_small_math'"'"' "$((169*847+57))"', (169*847+57, printf '\n%s|%s\n' 'check_52718acb31008483bc868e2c467a1a98_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-27 00:20:56` | `cowrie.session.connect` |
| `2026-12-27 00:20:57` | `cowrie.client.version` |
| `2026-12-27 00:20:57` | `cowrie.client.kex` |
| `2026-12-27 00:20:59` | `cowrie.login.success` |
| `2026-12-27 00:21:01` | `cowrie.client.size` |
| `2026-12-27 00:21:01` | `cowrie.session.params` |
| `2026-12-27 00:21:02` | `cowrie.command.input` |
| `2026-12-27 00:21:02` | `cowrie.command.input` |
| `2026-12-27 00:21:02` | `cowrie.command.input` |
| `2026-12-27 00:21:02` | `cowrie.command.input` |
| `2026-12-27 00:21:02` | `cowrie.command.input` |
| `2026-12-27 00:21:02` | `cowrie.command.input` |
| `2026-12-27 00:21:02` | `cowrie.command.input` |
| `2026-12-27 00:21:02` | `cowrie.command.input` |
| `2026-12-27 00:21:02` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `2.57.122[.]150` to AbuseIPDB if not already reported
- [ ] Block `2.57.122[.]150` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-3b5c49c09f92

| Field | Detail |
|---|---|
| **Source IP** | `77.90.185[.]29` |
| **First Seen** | 2026-12-27 00:22 |
| **Last Seen** | 2026-12-27 00:22 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-27 00:22:09` | `cowrie.session.connect` |
| `2026-12-27 00:22:09` | `cowrie.client.version` |
| `2026-12-27 00:22:09` | `cowrie.client.kex` |
| `2026-12-27 00:22:09` | `cowrie.login.success` |
| `2026-12-27 00:22:09` | `cowrie.direct-tcpip.request` |
| `2026-12-27 00:22:09` | `cowrie.direct-tcpip.ja4` |
| `2026-12-27 00:22:09` | `cowrie.direct-tcpip.data` |
| `2026-12-27 00:22:09` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `77.90.185[.]29` to AbuseIPDB if not already reported
- [ ] Block `77.90.185[.]29` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-1efd30c23aa6

| Field | Detail |
|---|---|
| **Source IP** | `2.57.122[.]150` |
| **First Seen** | 2026-12-27 00:22 |
| **Last Seen** | 2026-12-27 00:22 |
| **Session Duration** | 9s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_551aacca4d254ebc8404f59e15e61f42_small_control'"'"' '"'"'check_551aacca4d254ebc8404f59e15e61f42'"'"'', printf '\n%s|%s\n' 'check_551aacca4d254ebc8404f59e15e61f42_small_control' 'check_551aacca4d254ebc8404f59e15e61f42', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_551aacca4d254ebc8404f59e15e61f42_small_math'"'"' "$((850*631+59))"', (850*631+59, printf '\n%s|%s\n' 'check_551aacca4d254ebc8404f59e15e61f42_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-27 00:22:31` | `cowrie.session.connect` |
| `2026-12-27 00:22:32` | `cowrie.client.version` |
| `2026-12-27 00:22:32` | `cowrie.client.kex` |
| `2026-12-27 00:22:34` | `cowrie.login.success` |
| `2026-12-27 00:22:36` | `cowrie.client.size` |
| `2026-12-27 00:22:38` | `cowrie.session.params` |
| `2026-12-27 00:22:39` | `cowrie.command.input` |
| `2026-12-27 00:22:39` | `cowrie.command.input` |
| `2026-12-27 00:22:39` | `cowrie.command.input` |
| `2026-12-27 00:22:39` | `cowrie.command.input` |
| `2026-12-27 00:22:39` | `cowrie.command.input` |
| `2026-12-27 00:22:39` | `cowrie.command.input` |
| `2026-12-27 00:22:39` | `cowrie.command.input` |
| `2026-12-27 00:22:39` | `cowrie.command.input` |
| `2026-12-27 00:22:39` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `2.57.122[.]150` to AbuseIPDB if not already reported
- [ ] Block `2.57.122[.]150` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-c66c69defc9c

| Field | Detail |
|---|---|
| **Source IP** | `2.57.122[.]150` |
| **First Seen** | 2026-12-27 00:24 |
| **Last Seen** | 2026-12-27 00:24 |
| **Session Duration** | 7s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_705bc32c2b5ddaed93cdaad3849f1d7b_small_control'"'"' '"'"'check_705bc32c2b5ddaed93cdaad3849f1d7b'"'"'', printf '\n%s|%s\n' 'check_705bc32c2b5ddaed93cdaad3849f1d7b_small_control' 'check_705bc32c2b5ddaed93cdaad3849f1d7b', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_705bc32c2b5ddaed93cdaad3849f1d7b_small_math'"'"' "$((848*415+52))"', (848*415+52, printf '\n%s|%s\n' 'check_705bc32c2b5ddaed93cdaad3849f1d7b_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-27 00:24:04` | `cowrie.session.connect` |
| `2026-12-27 00:24:04` | `cowrie.client.version` |
| `2026-12-27 00:24:04` | `cowrie.client.kex` |
| `2026-12-27 00:24:07` | `cowrie.login.success` |
| `2026-12-27 00:24:08` | `cowrie.client.size` |
| `2026-12-27 00:24:09` | `cowrie.session.params` |
| `2026-12-27 00:24:09` | `cowrie.command.input` |
| `2026-12-27 00:24:09` | `cowrie.command.input` |
| `2026-12-27 00:24:09` | `cowrie.command.input` |
| `2026-12-27 00:24:09` | `cowrie.command.input` |
| `2026-12-27 00:24:09` | `cowrie.command.input` |
| `2026-12-27 00:24:09` | `cowrie.command.input` |
| `2026-12-27 00:24:09` | `cowrie.command.input` |
| `2026-12-27 00:24:09` | `cowrie.command.input` |
| `2026-12-27 00:24:09` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `2.57.122[.]150` to AbuseIPDB if not already reported
- [ ] Block `2.57.122[.]150` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-01d360a05f8b

| Field | Detail |
|---|---|
| **Source IP** | `138.226.239[.]234` |
| **First Seen** | 2026-12-27 00:24 |
| **Last Seen** | 2026-12-27 00:24 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-27 00:24:31` | `cowrie.session.connect` |
| `2026-12-27 00:24:31` | `cowrie.client.version` |
| `2026-12-27 00:24:31` | `cowrie.client.kex` |
| `2026-12-27 00:24:31` | `cowrie.login.success` |
| `2026-12-27 00:24:32` | `cowrie.direct-tcpip.request` |
| `2026-12-27 00:24:32` | `cowrie.direct-tcpip.ja4` |
| `2026-12-27 00:24:32` | `cowrie.direct-tcpip.data` |
| `2026-12-27 00:24:32` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `138.226.239[.]234` to AbuseIPDB if not already reported
- [ ] Block `138.226.239[.]234` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-6c23a40e0531

| Field | Detail |
|---|---|
| **Source IP** | `2.57.122[.]150` |
| **First Seen** | 2026-12-27 00:25 |
| **Last Seen** | 2026-12-27 00:25 |
| **Session Duration** | 8s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_810d0faa3036cfeba130fb97404e936f_small_control'"'"' '"'"'check_810d0faa3036cfeba130fb97404e936f'"'"'', printf '\n%s|%s\n' 'check_810d0faa3036cfeba130fb97404e936f_small_control' 'check_810d0faa3036cfeba130fb97404e936f', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_810d0faa3036cfeba130fb97404e936f_small_math'"'"' "$((137*47+58))"', (137*47+58, printf '\n%s|%s\n' 'check_810d0faa3036cfeba130fb97404e936f_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-27 00:25:36` | `cowrie.session.connect` |
| `2026-12-27 00:25:36` | `cowrie.client.version` |
| `2026-12-27 00:25:36` | `cowrie.client.kex` |
| `2026-12-27 00:25:38` | `cowrie.login.success` |
| `2026-12-27 00:25:40` | `cowrie.client.size` |
| `2026-12-27 00:25:40` | `cowrie.session.params` |
| `2026-12-27 00:25:41` | `cowrie.command.input` |
| `2026-12-27 00:25:41` | `cowrie.command.input` |
| `2026-12-27 00:25:41` | `cowrie.command.input` |
| `2026-12-27 00:25:41` | `cowrie.command.input` |
| `2026-12-27 00:25:41` | `cowrie.command.input` |
| `2026-12-27 00:25:41` | `cowrie.command.input` |
| `2026-12-27 00:25:41` | `cowrie.command.input` |
| `2026-12-27 00:25:41` | `cowrie.command.input` |
| `2026-12-27 00:25:41` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `2.57.122[.]150` to AbuseIPDB if not already reported
- [ ] Block `2.57.122[.]150` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-69d7e2726f4b

| Field | Detail |
|---|---|
| **Source IP** | `2.57.122[.]150` |
| **First Seen** | 2026-12-27 00:27 |
| **Last Seen** | 2026-12-27 00:27 |
| **Session Duration** | 7s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_1baef1f41fdc3fc3785b9a722066c472_small_control'"'"' '"'"'check_1baef1f41fdc3fc3785b9a722066c472'"'"'', printf '\n%s|%s\n' 'check_1baef1f41fdc3fc3785b9a722066c472_small_control' 'check_1baef1f41fdc3fc3785b9a722066c472', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_1baef1f41fdc3fc3785b9a722066c472_small_math'"'"' "$((108*499+6))"', (108*499+6, printf '\n%s|%s\n' 'check_1baef1f41fdc3fc3785b9a722066c472_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-27 00:27:07` | `cowrie.session.connect` |
| `2026-12-27 00:27:07` | `cowrie.client.version` |
| `2026-12-27 00:27:07` | `cowrie.client.kex` |
| `2026-12-27 00:27:09` | `cowrie.login.success` |
| `2026-12-27 00:27:11` | `cowrie.client.size` |
| `2026-12-27 00:27:11` | `cowrie.session.params` |
| `2026-12-27 00:27:12` | `cowrie.command.input` |
| `2026-12-27 00:27:12` | `cowrie.command.input` |
| `2026-12-27 00:27:12` | `cowrie.command.input` |
| `2026-12-27 00:27:12` | `cowrie.command.input` |
| `2026-12-27 00:27:12` | `cowrie.command.input` |
| `2026-12-27 00:27:12` | `cowrie.command.input` |
| `2026-12-27 00:27:12` | `cowrie.command.input` |
| `2026-12-27 00:27:12` | `cowrie.command.input` |
| `2026-12-27 00:27:12` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `2.57.122[.]150` to AbuseIPDB if not already reported
- [ ] Block `2.57.122[.]150` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-40c8366423cd

| Field | Detail |
|---|---|
| **Source IP** | `2.57.122[.]150` |
| **First Seen** | 2026-12-27 00:28 |
| **Last Seen** | 2026-12-27 00:28 |
| **Session Duration** | 10s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_ea46a512f7ab1f1f92b4b0fb4125760e_small_control'"'"' '"'"'check_ea46a512f7ab1f1f92b4b0fb4125760e'"'"'', printf '\n%s|%s\n' 'check_ea46a512f7ab1f1f92b4b0fb4125760e_small_control' 'check_ea46a512f7ab1f1f92b4b0fb4125760e', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_ea46a512f7ab1f1f92b4b0fb4125760e_small_math'"'"' "$((155*637+29))"', (155*637+29, printf '\n%s|%s\n' 'check_ea46a512f7ab1f1f92b4b0fb4125760e_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-27 00:28:37` | `cowrie.session.connect` |
| `2026-12-27 00:28:38` | `cowrie.client.version` |
| `2026-12-27 00:28:38` | `cowrie.client.kex` |
| `2026-12-27 00:28:40` | `cowrie.login.success` |
| `2026-12-27 00:28:44` | `cowrie.client.size` |
| `2026-12-27 00:28:45` | `cowrie.session.params` |
| `2026-12-27 00:28:45` | `cowrie.command.input` |
| `2026-12-27 00:28:45` | `cowrie.command.input` |
| `2026-12-27 00:28:45` | `cowrie.command.input` |
| `2026-12-27 00:28:45` | `cowrie.command.input` |
| `2026-12-27 00:28:45` | `cowrie.command.input` |
| `2026-12-27 00:28:45` | `cowrie.command.input` |
| `2026-12-27 00:28:45` | `cowrie.command.input` |
| `2026-12-27 00:28:45` | `cowrie.command.input` |
| `2026-12-27 00:28:45` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `2.57.122[.]150` to AbuseIPDB if not already reported
- [ ] Block `2.57.122[.]150` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-89f16556c4d5

| Field | Detail |
|---|---|
| **Source IP** | `2.57.122[.]150` |
| **First Seen** | 2026-12-27 00:30 |
| **Last Seen** | 2026-12-27 00:30 |
| **Session Duration** | 8s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_1582ffa9fa615b752743cbae32efd507_small_control'"'"' '"'"'check_1582ffa9fa615b752743cbae32efd507'"'"'', printf '\n%s|%s\n' 'check_1582ffa9fa615b752743cbae32efd507_small_control' 'check_1582ffa9fa615b752743cbae32efd507', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_1582ffa9fa615b752743cbae32efd507_small_math'"'"' "$((522*44+75))"', (522*44+75, printf '\n%s|%s\n' 'check_1582ffa9fa615b752743cbae32efd507_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-27 00:30:10` | `cowrie.session.connect` |
| `2026-12-27 00:30:11` | `cowrie.client.version` |
| `2026-12-27 00:30:11` | `cowrie.client.kex` |
| `2026-12-27 00:30:13` | `cowrie.login.success` |
| `2026-12-27 00:30:15` | `cowrie.client.size` |
| `2026-12-27 00:30:15` | `cowrie.session.params` |
| `2026-12-27 00:30:16` | `cowrie.command.input` |
| `2026-12-27 00:30:16` | `cowrie.command.input` |
| `2026-12-27 00:30:16` | `cowrie.command.input` |
| `2026-12-27 00:30:16` | `cowrie.command.input` |
| `2026-12-27 00:30:16` | `cowrie.command.input` |
| `2026-12-27 00:30:16` | `cowrie.command.input` |
| `2026-12-27 00:30:16` | `cowrie.command.input` |
| `2026-12-27 00:30:16` | `cowrie.command.input` |
| `2026-12-27 00:30:16` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `2.57.122[.]150` to AbuseIPDB if not already reported
- [ ] Block `2.57.122[.]150` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-dc9bbc33c9ac

| Field | Detail |
|---|---|
| **Source IP** | `2.57.122[.]150` |
| **First Seen** | 2026-12-27 00:31 |
| **Last Seen** | 2026-12-27 00:31 |
| **Session Duration** | 7s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_be1539b4c02f15cf9e7c11ee00e10e81_small_control'"'"' '"'"'check_be1539b4c02f15cf9e7c11ee00e10e81'"'"'', printf '\n%s|%s\n' 'check_be1539b4c02f15cf9e7c11ee00e10e81_small_control' 'check_be1539b4c02f15cf9e7c11ee00e10e81', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_be1539b4c02f15cf9e7c11ee00e10e81_small_math'"'"' "$((806*899+65))"', (806*899+65, printf '\n%s|%s\n' 'check_be1539b4c02f15cf9e7c11ee00e10e81_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-27 00:31:42` | `cowrie.session.connect` |
| `2026-12-27 00:31:43` | `cowrie.client.version` |
| `2026-12-27 00:31:43` | `cowrie.client.kex` |
| `2026-12-27 00:31:45` | `cowrie.login.success` |
| `2026-12-27 00:31:47` | `cowrie.client.size` |
| `2026-12-27 00:31:47` | `cowrie.session.params` |
| `2026-12-27 00:31:48` | `cowrie.command.input` |
| `2026-12-27 00:31:48` | `cowrie.command.input` |
| `2026-12-27 00:31:48` | `cowrie.command.input` |
| `2026-12-27 00:31:48` | `cowrie.command.input` |
| `2026-12-27 00:31:48` | `cowrie.command.input` |
| `2026-12-27 00:31:48` | `cowrie.command.input` |
| `2026-12-27 00:31:48` | `cowrie.command.input` |
| `2026-12-27 00:31:48` | `cowrie.command.input` |
| `2026-12-27 00:31:48` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `2.57.122[.]150` to AbuseIPDB if not already reported
- [ ] Block `2.57.122[.]150` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### Additional priority cases (73) — compact view

| Case | Severity | Source IP | First Seen | Auth | Cmds | DL | TTPs |
|---|---|---|---|---|---|---|---|
| IR-f8b803acebac | HIGH | `2.57.122[.]150` | 2026-12-27 00:33 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-62cc5a430c26 | HIGH | `190.149.6[.]54` | 2026-12-27 00:33 | Y | 0 | 0 | `T1078 · T1592` |
| IR-37682c5c52e4 | HIGH | `2.57.122[.]150` | 2026-12-27 00:34 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-4debb8a5f820 | HIGH | `193.47.62[.]147` | 2026-12-27 00:35 | Y | 1 | 0 | `T1078 · T1592` |
| IR-3e5cef7da6a8 | HIGH | `138.226.239[.]233` | 2026-12-27 00:35 | Y | 0 | 0 | `T1078 · T1592` |
| IR-147693635bda | HIGH | `2.57.122[.]150` | 2026-12-27 00:36 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-7477e6e4649c | HIGH | `2.57.122[.]150` | 2026-12-27 00:38 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-2ca78f007f92 | HIGH | `2.57.122[.]150` | 2026-12-27 00:39 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-de467b52948e | HIGH | `2.57.122[.]150` | 2026-12-27 00:41 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-5b9b2543fdf0 | HIGH | `2.57.122[.]150` | 2026-12-27 00:42 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-d4a82cc6864f | HIGH | `2.57.122[.]150` | 2026-12-27 00:44 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-35359592d7d0 | HIGH | `2.57.122[.]150` | 2026-12-27 00:45 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-57c541a3e54a | HIGH | `118.89.116[.]137` | 2026-12-27 00:47 | Y | 0 | 0 | `T1078 · T1592` |
| IR-7cb703c58d57 | HIGH | `2.57.122[.]150` | 2026-12-27 00:47 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-78584c297486 | HIGH | `2.57.122[.]150` | 2026-12-27 00:48 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-c3956944d7e5 | HIGH | `2.57.122[.]150` | 2026-12-27 00:50 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-ff8ee822af36 | HIGH | `2.57.122[.]150` | 2026-12-27 00:52 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-0fc09bb61042 | HIGH | `2.57.122[.]150` | 2026-12-27 00:53 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-36236b95b5a6 | HIGH | `2.57.122[.]150` | 2026-12-27 00:55 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-2fbecda0667d | HIGH | `2.57.122[.]150` | 2026-12-27 00:56 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-573ae2d1eb97 | HIGH | `2.57.122[.]150` | 2026-12-27 00:57 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-1f905c248803 | HIGH | `2.57.122[.]150` | 2026-12-27 00:59 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-c488e6b99014 | HIGH | `190.6.16[.]35` | 2026-12-27 01:05 | Y | 0 | 0 | `T1078 · T1592` |
| IR-11701128cadf | HIGH | `67.60.36[.]204` | 2026-12-27 01:07 | Y | 9 | 0 | `T1057 · T1078 · T1083` |
| IR-a5a560d925a2 | HIGH | `49.51.195[.]89` | 2026-12-27 01:14 | Y | 0 | 0 | `T1078` |
| IR-77a9e4e9082e | HIGH | `129.121.101[.]230` | 2026-12-27 01:19 | Y | 0 | 0 | `T1078 · T1592` |
| IR-c4015ca17a40 | HIGH | `8.138.199[.]94` | 2026-12-27 01:24 | Y | 0 | 0 | `T1078 · T1592` |
| IR-4d390217b625 | HIGH | `45.194.92[.]71` | 2026-12-27 01:26 | Y | 0 | 0 | `T1078 · T1592` |
| IR-0e69db7d0610 | HIGH | `154.16.200[.]117` | 2026-12-27 01:28 | Y | 0 | 0 | `T1078 · T1592` |
| IR-2ae93a46b8b0 | HIGH | `113.161.222[.]150` | 2026-12-27 01:28 | Y | 0 | 0 | `T1078 · T1592` |
| IR-6975d1a2f497 | HIGH | `4.210.91[.]174` | 2026-12-27 01:34 | Y | 0 | 0 | `T1078 · T1592` |
| IR-eabac3e435c5 | HIGH | `47.253.147[.]196` | 2026-12-27 01:35 | Y | 0 | 0 | `T1078 · T1592` |
| IR-a33b282a77a7 | HIGH | `43.153.140[.]208` | 2026-12-27 01:35 | Y | 0 | 0 | `T1078 · T1592` |
| IR-b893d011ec4a | HIGH | `1.222.80[.]212` | 2026-12-27 01:35 | Y | 0 | 0 | `T1078 · T1592` |
| IR-b36c0d7404c2 | HIGH | `45.175.184[.]154` | 2026-12-27 01:36 | Y | 0 | 0 | `T1078 · T1592` |
| IR-db5020236cad | HIGH | `182.70.254[.]196` | 2026-12-27 01:38 | Y | 0 | 0 | `T1078 · T1592` |
| IR-30b5109441a3 | HIGH | `175.119.225[.]92` | 2026-12-27 01:39 | Y | 0 | 0 | `T1078 · T1592` |
| IR-3c5590eeaf9d | HIGH | `45.194.92[.]73` | 2026-12-27 01:40 | Y | 0 | 0 | `T1078 · T1592` |
| IR-eacea074b5f1 | HIGH | `169.58.255[.]62` | 2026-12-27 01:46 | Y | 0 | 0 | `T1078 · T1592` |
| IR-a13d24d1ae2e | HIGH | `182.44.2[.]17` | 2026-12-27 01:46 | Y | 0 | 0 | `T1078 · T1592` |
| IR-c0d6f354e498 | HIGH | `185.152.45[.]241` | 2026-12-27 01:49 | Y | 0 | 0 | `T1078 · T1592` |
| IR-22f0231d712d | HIGH | `128.199.52[.]45` | 2026-12-27 01:50 | Y | 0 | 0 | `T1078 · T1592` |
| IR-1d913ccb638c | HIGH | `200.91.199[.]226` | 2026-12-27 01:50 | Y | 0 | 0 | `T1078 · T1592` |
| IR-a1ebc8d00c3c | HIGH | `92.47.46[.]174` | 2026-12-27 01:52 | Y | 0 | 0 | `T1078 · T1592` |
| IR-d8eb31454737 | HIGH | `47.94.156[.]32` | 2026-12-27 01:52 | Y | 0 | 0 | `T1078 · T1592` |
| IR-256790650d1f | HIGH | `221.161.235[.]168` | 2026-12-27 01:58 | Y | 0 | 0 | `T1078 · T1592` |
| IR-65e338980ed6 | HIGH | `202.59.208[.]104` | 2026-12-27 01:59 | Y | 0 | 0 | `T1078 · T1592` |
| IR-847b2466d687 | HIGH | `171.25.158[.]74` | 2026-12-27 01:59 | Y | 0 | 0 | `T1078 · T1592` |
| IR-de7086f1d33e | HIGH | `193.47.62[.]147` | 2026-12-27 02:01 | Y | 1 | 0 | `T1078 · T1592` |
| IR-1281125d02bb | HIGH | `93.123.109[.]183` | 2026-12-27 02:02 | Y | 1 | 0 | `T1078 · T1592` |
| IR-e0c3270df10c | HIGH | `142.93.116[.]14` | 2026-12-27 02:05 | Y | 0 | 0 | `T1078 · T1592` |
| IR-3611d8cba4e2 | HIGH | `178.62.23[.]202` | 2026-12-27 02:05 | Y | 0 | 0 | `T1078 · T1592` |
| IR-8a0bf8264249 | HIGH | `185.116.194[.]231` | 2026-12-27 02:06 | Y | 0 | 0 | `T1078 · T1592` |
| IR-ce6bd4929f44 | HIGH | `103.230.155[.]18` | 2026-12-27 02:07 | Y | 0 | 0 | `T1078 · T1592` |
| IR-c8d0dc1286bc | HIGH | `8.222.129[.]204` | 2026-12-27 02:07 | Y | 0 | 0 | `T1078 · T1592` |
| IR-df82c38a7464 | HIGH | `103.144.246[.]94` | 2026-12-27 02:09 | Y | 0 | 0 | `T1078 · T1592` |
| IR-c780447547ca | HIGH | `139.59.31[.]108` | 2026-12-27 02:09 | Y | 0 | 0 | `T1078 · T1592` |
| IR-b8d7f962eb40 | HIGH | `199.165.159[.]145` | 2026-12-27 02:11 | Y | 3 | 0 | `T1078` |
| IR-2ed03166a749 | HIGH | `8.219.234[.]169` | 2026-12-27 02:12 | Y | 0 | 0 | `T1078 · T1592` |
| IR-96762cd96f0e | HIGH | `74.225.156[.]91` | 2026-12-27 02:16 | Y | 9 | 0 | `T1057 · T1078 · T1083` |
| IR-b25a4668ef93 | HIGH | `77.90.185[.]29` | 2026-12-27 02:25 | Y | 0 | 0 | `T1078 · T1592` |
| IR-d02c72784d35 | HIGH | `138.226.239[.]234` | 2026-12-27 02:36 | Y | 0 | 0 | `T1078 · T1592` |
| IR-5fa198370901 | HIGH | `35.237.89[.]18` | 2026-12-27 02:42 | Y | 0 | 0 | `T1078` |
| IR-e370d9672ed2 | HIGH | `35.237.89[.]18` | 2026-12-27 02:44 | Y | 4 | 0 | `T1059.004 · T1078` |
| IR-942e3f0efa0f | HIGH | `8.222.199[.]33` | 2026-12-27 02:49 | Y | 0 | 0 | `T1078 · T1592` |
| IR-d78f31439899 | HIGH | `8.222.188[.]216` | 2026-12-27 02:50 | Y | 0 | 0 | `T1078 · T1592` |
| IR-2eced1a5bcbd | HIGH | `218.154.181[.]147` | 2026-12-27 02:51 | Y | 5 | 0 | `T1059.004 · T1078 · T1083` |
| IR-128b29d62269 | HIGH | `35.210.187[.]214` | 2026-12-27 02:52 | Y | 2 | 0 | `T1078` |
| IR-4bd4ea31ee91 | HIGH | `35.210.187[.]214` | 2026-12-27 02:52 | Y | 1 | 0 | `T1078` |
| IR-fee3779c7e46 | HIGH | `35.210.187[.]214` | 2026-12-27 02:52 | Y | 2 | 0 | `T1078` |
| IR-da570809e56b | HIGH | `35.210.187[.]214` | 2026-12-27 02:52 | Y | 0 | 0 | `T1078` |
| IR-e85755d0674c | HIGH | `35.210.187[.]214` | 2026-12-27 02:52 | Y | 13 | 0 | `T1078` |
| IR-af47853e8c74 | HIGH | `129.211.169[.]155` | 2026-12-27 02:53 | Y | 0 | 0 | `T1078 · T1592` |

---

## 📡 Reconnaissance Activity — Grouped by Source IP

> Repeated connect/close sessions with no auth success, commands, or downloads.
> Grouped within a 120-minute window per IP to reduce noise.

| IP | Sessions | First Seen | Last Seen | Duration | Login Attempts | TTPs | Severity |
|---|---|---|---|---|---|---|---|
| `193.47.62[.]147` | **2** | 2026-12-27 00:59 | 2026-12-27 02:44 | 0m | 2 | `T1110.001 · T1592` | 🟢 LOW |
| `103.118.50[.]227` | 1 | 2026-12-27 01:56 | 2026-12-27 01:58 | 120s | 0 | `T1592` | 🟢 LOW |
| `136.169.235[.]106` | 1 | 2026-12-27 01:42 | 2026-12-27 01:42 | 0s | 0 | `T1592` | 🟢 LOW |
| `139.19.117[.]129` | 1 | 2026-12-27 00:31 | 2026-12-27 00:31 | 9s | 2 | `T1110.001 · T1592` | 🟢 LOW |
| `141.98.11[.]154` | 1 | 2026-12-27 02:34 | 2026-12-27 02:34 | 0s | 0 | `T1592` | 🟢 LOW |
| `141.98.11[.]228` | 1 | 2026-12-27 01:16 | 2026-12-27 01:16 | 0s | 0 | `T1592` | 🟢 LOW |
| `141.98.11[.]81` | 1 | 2026-12-27 01:46 | 2026-12-27 01:46 | 0s | 0 | `T1592` | 🟢 LOW |
| `159.224.229[.]33` | 1 | 2026-12-27 00:27 | 2026-12-27 00:27 | 0s | 0 | `T1592` | 🟢 LOW |
| `170.231.237[.]214` | 1 | 2026-12-27 01:36 | 2026-12-27 01:36 | 6s | 0 | `T1592` | 🟢 LOW |
| `186.195.16[.]41` | 1 | 2026-12-27 00:00 | 2026-12-27 00:00 | 0s | 0 | `T1592` | 🟢 LOW |
| `190.55.93[.]58` | 1 | 2026-12-27 02:27 | 2026-12-27 02:27 | 0s | 0 | `T1592` | 🟢 LOW |
| `2.57.122[.]150` | 1 | 2026-12-27 00:09 | 2026-12-27 00:10 | 4s | 1 | `T1110.001 · T1592` | 🟢 LOW |
| `20.83.25[.]1` | 1 | 2026-12-27 01:26 | 2026-12-27 01:26 | 0s | 0 | `T1592` | 🟢 LOW |
| `213.177.179[.]80` | 1 | 2026-12-27 01:30 | 2026-12-27 01:30 | 10s | 0 | `T1592` | 🟢 LOW |
| `35.210.187[.]214` | 1 | 2026-12-27 02:52 | 2026-12-27 02:52 | 0s | 0 | `T1592` | 🟢 LOW |
| `35.237.89[.]18` | 1 | 2026-12-27 02:42 | 2026-12-27 02:42 | 0s | 0 | `T1592` | 🟢 LOW |
| `46.151.178[.]14` | 1 | 2026-12-27 00:23 | 2026-12-27 00:23 | 0s | 0 | `T1592` | 🟢 LOW |
| `49.51.195[.]89` | 1 | 2026-12-27 01:14 | 2026-12-27 01:14 | 0s | 0 | `T1592` | 🟢 LOW |
| `71.6.135[.]131` | 1 | 2026-12-27 01:21 | 2026-12-27 01:21 | 0s | 0 | `T1592` | 🟢 LOW |
| `76.38.247[.]132` | 1 | 2026-12-27 00:06 | 2026-12-27 00:06 | 0s | 0 | `T1592` | 🟢 LOW |
| `85.155.15[.]188` | 1 | 2026-12-27 01:41 | 2026-12-27 01:41 | 10s | 0 | `T1592` | 🟢 LOW |
| `85.217.149[.]52` | 1 | 2026-12-27 00:33 | 2026-12-27 00:33 | 0s | 0 | `T1592` | 🟢 LOW |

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
| `46.151.178[.]14` | NL | SINO WORLDWIDE TRADING LIMITED | **100** ⚠️ | 50 |
| `193.47.62[.]147` | NL | BESTDC LIMITED | **100** ⚠️ | 50 |
| `92.47.46[.]174` | KZ | JSC Kazakhtelecom | **100** ⚠️ | 50 |
| `186.195.16[.]41` | BR | BRASIL TECPAR | AMIGO | AVATO | **100** ⚠️ | 19 |
| `77.90.185[.]29` | LT | IIC RAIL LIMITED | **100** ⚠️ | 50 |
| `76.38.247[.]132` | US | Charter Communications LLC | **100** ⚠️ | 6 |
| `200.91.199[.]226` | CO | IFX NETWORKS COLOMBIA | **100** ⚠️ | 0 |
| `8.219.234[.]169` | SG | Alibaba Cloud (Singapore) Private Limited | **100** ⚠️ | 30 |
| `8.138.199[.]94` | CN | Aliyun Computing Co.LTD | **100** ⚠️ | 5 |
| `154.16.200[.]117` | US | Digital Energy Technologies Limited | **100** ⚠️ | 8 |

---

## 🎯 Top TTPs Observed (MITRE ATT&CK)

| TTP ID | Count |
|---|---|
| [T1592](https://attack.mitre.org/techniques/T1592) | 101 |
| [T1078](https://attack.mitre.org/techniques/T1078) | 98 |
| [T1059.004](https://attack.mitre.org/techniques/T1059/004) | 40 |
| [T1110.001](https://attack.mitre.org/techniques/T1110/001) | 6 |
| [T1083](https://attack.mitre.org/techniques/T1083) | 4 |

---

## 🔕 False Positive Summary (5 filtered)

| Reason | Count |
|---|---|
| AbuseIPDB score 0 below threshold 25 | 1 |
| Mass-scanner pattern: no commands, no downloads, ≤2 login attempts | 4 |

> FP threshold: AbuseIPDB score < 25. Known scanner ISPs auto-filtered.

---

## ⚙️ Pipeline Health

| Tool | Role | Status |
|---|---|---|
| Tool 05  | Network Monitor (port 2222) | ✅ HEALTHY |
| Tool 26  | Incident Timeline Generator | ✅ 126 cases |
| Tool 34  | Credential Extractor        | ✅ 317 attempts |
| Tool 35  | SSH Fingerprint Aggregator  | ✅ 13 fingerprints |
| Tool 36  | Command Clustering          | ✅ 48 clusters |
| Tool 27  | Threat Intel Feeder         | ✅ 74 IPs enriched |
| Tool 29  | False Positive Tracker      | ✅ 5 filtered (4.0%) |
| Tool 30  | Metric Exporter             | ✅ stats.json written |
| Tool 30b | ASN Clustering              | ✅ 43 ASNs |
| Tool 31  | Malware Analyzer            | ✅ 49 files |
| Tool 33  | YARA Classifier             | ✅ 39 classified |
| Tool 28  | SOC Handover Report         | ✅ This report (v2.2) |

> **Report grouping:** 98 priority case(s) shown individually · 22 recon entry/entries in table (1 group(s) consolidating 2 session(s)).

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
_Report time: 2026-12-27T03:16:34Z_
