# 🛡 THIR · SOC Shift Handover Report

| Field | Value |
|---|---|
| **Report Date** | 2026-12-06 |
| **Generated At** | 2026-12-06T04:43:28Z |
| **Shift Time** | 04:43 UTC |
| **Honeypot Status** | ✅ HEALTHY |
| **Source** | Cowrie SSH Honeypot · Oracle Cloud HA · Port 2222 |

---

## 📊 Executive Summary

| Metric | Value |
|---|---|
| Total Sessions Captured | **47** |
| Confirmed Threats | **41** |
| False Positives Filtered | **6** (12.8%) |
| Unique Attacker IPs | **22** |
| Countries of Origin | **15** |
| High Severity Cases | **27** |
| Medium Severity Cases | **0** |
| Low Severity Cases | **20** |
| Malware Samples Analyzed | **9** HIGH · **26** MED · 0 empty upload attempt(s) |

---

## 🔑 Credential Intelligence

| Metric | Value |
|---|---|
| Total Auth Attempts | **1417** |
| Unique Credential Pairs | **1416** |
| Unique Usernames | **6** |
| Unique Passwords | **1416** |
| Successful Auth Pairs | **1416** |

**Top Usernames:**

| Username | Attempts |
|---|---|
| `root` | 1410 |
| `support` | 2 |
| `user` | 2 |
| `admin` | 1 |
| `GET / HTTP/1.1` | 1 |

**Top Passwords:**

| Password | Attempts |
|---|---|
| `support` | 2 |
| `clips` | 1 |
| `cliff` | 1 |
| `clemente` | 1 |
| `charlie2` | 1 |

**Top Credential Pairs:**

| Username | Password | Attempts |
|---|---|---|
| `support` | `support` | 2 |
| `root` | `clips` | 1 |
| `root` | `cliff` | 1 |
| `root` | `clemente` | 1 |
| `root` | `charlie2` | 1 |

**⚠️ Successful Auth Pairs (Priority — cross-reference with IR cases):**

| Username | Password | Source IP | Timestamp |
|---|---|---|---|
| `root` | `clips` | `202.139.199.93` | 2026-12-06T01:52:32 |
| `root` | `cliff` | `202.139.199.93` | 2026-12-06T01:52:35 |
| `root` | `clemente` | `202.139.199.93` | 2026-12-06T01:52:37 |
| `root` | `charlie2` | `202.139.199.93` | 2026-12-06T01:52:40 |
| `root` | `camil` | `202.139.199.93` | 2026-12-06T01:52:43 |
| `root` | `burning` | `202.139.199.93` | 2026-12-06T01:52:45 |
| `root` | `buckley` | `202.139.199.93` | 2026-12-06T01:52:48 |
| `admin` | `admin` | `195.178.110.204` | 2026-12-06T01:52:50 |
| `root` | `booyah` | `202.139.199.93` | 2026-12-06T01:52:51 |
| `root` | `boobear` | `202.139.199.93` | 2026-12-06T01:52:54 |
| `root` | `bonanza` | `202.139.199.93` | 2026-12-06T01:52:57 |
| `root` | `bedford` | `202.139.199.93` | 2026-12-06T01:52:59 |
| `root` | `bathing` | `202.139.199.93` | 2026-12-06T01:53:02 |
| `root` | `alinka` | `202.139.199.93` | 2026-12-06T01:53:05 |
| `root` | `aisan` | `202.139.199.93` | 2026-12-06T01:53:07 |
| `root` | `5000` | `202.139.199.93` | 2026-12-06T01:53:10 |
| `root` | `49ers` | `202.139.199.93` | 2026-12-06T01:53:13 |
| `root` | `334455` | `202.139.199.93` | 2026-12-06T01:53:15 |
| `root` | `31051982` | `202.139.199.93` | 2026-12-06T01:53:18 |
| `root` | `29111988` | `202.139.199.93` | 2026-12-06T01:53:21 |
_… 1396 more successful pair(s) in credentials.json_

---

## 🖥 SSH Fingerprint Intelligence

| Metric | Value |
|---|---|
| Total Sessions Parsed | **47** |
| Sessions with Fingerprint | **7** |
| Unique HASSH Fingerprints | **7** |

**Client Family Distribution:**

| Client Family | Sessions |
|---|---|
| Go SSH scanner | 26 |
| libssh | 1 |
| Unknown | 1 |
| OpenSSH | 1 |

**⚠️ Botnet/Scanner KEX Signatures Detected:**

| HASSH | Signature | Sessions | IPs |
|---|---|---|---|
| `2ec37a7cc8da...` | Mirai/variant | 19 | 1 |
| `01ca35584ad5...` | Modern SSH client | 3 | 1 |
| `16443846184e...` | Generic scanner | 3 | 3 |
| `eff4c24daffc...` | Modern SSH client | 1 | 1 |
| `f555226df196...` | Mirai/variant | 1 | 1 |

**Top Fingerprints:**

| HASSH | Client | Sessions | IPs | Botnet Sig |
|---|---|---|---|---|
| `2ec37a7cc8da...` | Go SSH scanner | 19 | 1 | Mirai/variant |
| `01ca35584ad5...` | Go SSH scanner | 3 | 1 | Modern SSH client |
| `16443846184e...` | Go SSH scanner | 3 | 3 | Generic scanner |
| `eff4c24daffc...` | Go SSH scanner | 1 | 1 | Modern SSH client |
| `f555226df196...` | libssh | 1 | 1 | Mirai/variant |
| `dd9bcf093c35...` | Unknown | 1 | 1 | Mirai/variant |
| `bc9e7273cde2...` | OpenSSH | 1 | 1 | Mirai/variant |

---

## 🌐 ASN Cluster Intelligence

| Metric | Value |
|---|---|
| Total IPs Analysed | **22** |
| Unique ASNs | **13** |
| High-Risk ASNs | **10** |
| Anon Infrastructure ASNs | **0** |

**Top Attack ASNs:**

| ASN | Provider | IPs | Risk |
|---|---|---|---|
| `AS0` |  | 10 | HIGH |
| `AS45090` | Shenzhen Tencent Computer Systems Company Limited | 1 | HIGH |
| `AS137718` | Beijing Volcano Engine Technology Co., Ltd. | 1 | HIGH |
| `AS8075` | Microsoft Corporation | 1 | HIGH |
| `AS211298` | Driftnet Ltd | 1 | HIGH |
| `AS4837` | CHINA UNICOM China169 Backbone | 1 | HIGH |
| `AS25369` | Hydra Communications Ltd | 1 | LOW |
| `AS37680` | Cool Ideas Service Provider (Pty) Ltd | 1 | LOW |

---

---

## 🚨 Priority Cases — Immediate Attention (27)

> Cases with auth success, command execution, or file downloads.
> Each requires individual review. Never grouped.

### 🔴 HIGH · IR-63e663207a3b

| Field | Detail |
|---|---|
| **Source IP** | `202.139.199[.]93` |
| **First Seen** | 2026-12-06 01:52 |
| **Last Seen** | 2026-12-06 01:52 |
| **Session Duration** | 2s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `echo -e "\x6F\x6B"` |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-06 01:52:31` | `cowrie.session.connect` |
| `2026-12-06 01:52:31` | `cowrie.client.version` |
| `2026-12-06 01:52:31` | `cowrie.client.kex` |
| `2026-12-06 01:52:32` | `cowrie.login.success` |
| `2026-12-06 01:52:33` | `cowrie.session.params` |
| `2026-12-06 01:52:33` | `cowrie.command.input` |
| `2026-12-06 01:52:33` | `cowrie.log.closed` |
| `2026-12-06 01:52:33` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `202.139.199[.]93` to AbuseIPDB if not already reported
- [ ] Block `202.139.199[.]93` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-bc8bd456bd6f

| Field | Detail |
|---|---|
| **Source IP** | `195.178.110[.]204` |
| **First Seen** | 2026-12-06 01:52 |
| **Last Seen** | 2026-12-06 01:52 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-06 01:52:50` | `cowrie.login.success` |
| `2026-12-06 01:52:50` | `cowrie.session.params` |

**Recommended Actions:**
- [ ] Submit `195.178.110[.]204` to AbuseIPDB if not already reported
- [ ] Block `195.178.110[.]204` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-f7f885bc0476

| Field | Detail |
|---|---|
| **Source IP** | `2.57.122[.]209` |
| **First Seen** | 2026-12-06 01:54 |
| **Last Seen** | 2026-12-06 01:54 |
| **Session Duration** | 16s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_b7f216ef3d196c2832bc987e77213293_small_control'"'"' '"'"'check_b7f216ef3d196c2832bc987e77213293'"'"'', printf '\n%s|%s\n' 'check_b7f216ef3d196c2832bc987e77213293_small_control' 'check_b7f216ef3d196c2832bc987e77213293', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_b7f216ef3d196c2832bc987e77213293_small_math'"'"' "$((232*917+46))"', (232*917+46, printf '\n%s|%s\n' 'check_b7f216ef3d196c2832bc987e77213293_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-06 01:54:41` | `cowrie.session.connect` |
| `2026-12-06 01:54:42` | `cowrie.client.version` |
| `2026-12-06 01:54:42` | `cowrie.client.kex` |
| `2026-12-06 01:54:47` | `cowrie.login.success` |
| `2026-12-06 01:54:50` | `cowrie.client.size` |
| `2026-12-06 01:54:52` | `cowrie.session.params` |
| `2026-12-06 01:54:52` | `cowrie.command.input` |
| `2026-12-06 01:54:52` | `cowrie.command.input` |
| `2026-12-06 01:54:52` | `cowrie.command.input` |
| `2026-12-06 01:54:52` | `cowrie.command.input` |
| `2026-12-06 01:54:52` | `cowrie.command.input` |
| `2026-12-06 01:54:52` | `cowrie.command.input` |
| `2026-12-06 01:54:52` | `cowrie.command.input` |
| `2026-12-06 01:54:53` | `cowrie.command.input` |
| `2026-12-06 01:54:53` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `2.57.122[.]209` to AbuseIPDB if not already reported
- [ ] Block `2.57.122[.]209` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-6ef7ac6e14e8

| Field | Detail |
|---|---|
| **Source IP** | `176.53.159[.]196` |
| **First Seen** | 2026-12-06 01:56 |
| **Last Seen** | 2026-12-06 01:56 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-06 01:56:38` | `cowrie.session.connect` |
| `2026-12-06 01:56:38` | `cowrie.client.version` |
| `2026-12-06 01:56:38` | `cowrie.client.kex` |
| `2026-12-06 01:56:38` | `cowrie.login.success` |
| `2026-12-06 01:56:39` | `cowrie.direct-tcpip.request` |
| `2026-12-06 01:56:39` | `cowrie.direct-tcpip.data` |
| `2026-12-06 01:56:39` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `176.53.159[.]196` to AbuseIPDB if not already reported
- [ ] Block `176.53.159[.]196` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-1e502d67469b

| Field | Detail |
|---|---|
| **Source IP** | `2.57.122[.]209` |
| **First Seen** | 2026-12-06 01:56 |
| **Last Seen** | 2026-12-06 01:56 |
| **Session Duration** | 11s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_10ae4c7a68b6e02b10ded7f95208c8f3_small_control'"'"' '"'"'check_10ae4c7a68b6e02b10ded7f95208c8f3'"'"'', printf '\n%s|%s\n' 'check_10ae4c7a68b6e02b10ded7f95208c8f3_small_control' 'check_10ae4c7a68b6e02b10ded7f95208c8f3', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_10ae4c7a68b6e02b10ded7f95208c8f3_small_math'"'"' "$((283*750+3))"', (283*750+3, printf '\n%s|%s\n' 'check_10ae4c7a68b6e02b10ded7f95208c8f3_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-06 01:56:39` | `cowrie.session.connect` |
| `2026-12-06 01:56:39` | `cowrie.client.version` |
| `2026-12-06 01:56:39` | `cowrie.client.kex` |
| `2026-12-06 01:56:42` | `cowrie.login.success` |
| `2026-12-06 01:56:45` | `cowrie.client.size` |
| `2026-12-06 01:56:45` | `cowrie.session.params` |
| `2026-12-06 01:56:46` | `cowrie.command.input` |
| `2026-12-06 01:56:46` | `cowrie.command.input` |
| `2026-12-06 01:56:46` | `cowrie.command.input` |
| `2026-12-06 01:56:46` | `cowrie.command.input` |
| `2026-12-06 01:56:46` | `cowrie.command.input` |
| `2026-12-06 01:56:46` | `cowrie.command.input` |
| `2026-12-06 01:56:46` | `cowrie.command.input` |
| `2026-12-06 01:56:46` | `cowrie.command.input` |
| `2026-12-06 01:56:46` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `2.57.122[.]209` to AbuseIPDB if not already reported
- [ ] Block `2.57.122[.]209` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-1f8b2618b5bd

| Field | Detail |
|---|---|
| **Source IP** | `2.57.122[.]209` |
| **First Seen** | 2026-12-06 01:58 |
| **Last Seen** | 2026-12-06 01:58 |
| **Session Duration** | 16s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_969c5e4de69bf1d198ffdbbc480b7733_small_control'"'"' '"'"'check_969c5e4de69bf1d198ffdbbc480b7733'"'"'', printf '\n%s|%s\n' 'check_969c5e4de69bf1d198ffdbbc480b7733_small_control' 'check_969c5e4de69bf1d198ffdbbc480b7733', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_969c5e4de69bf1d198ffdbbc480b7733_small_math'"'"' "$((671*358+48))"', (671*358+48, printf '\n%s|%s\n' 'check_969c5e4de69bf1d198ffdbbc480b7733_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-06 01:58:34` | `cowrie.session.connect` |
| `2026-12-06 01:58:34` | `cowrie.client.version` |
| `2026-12-06 01:58:34` | `cowrie.client.kex` |
| `2026-12-06 01:58:35` | `cowrie.login.success` |
| `2026-12-06 01:58:37` | `cowrie.client.size` |
| `2026-12-06 01:58:37` | `cowrie.session.params` |
| `2026-12-06 01:58:40` | `cowrie.command.input` |
| `2026-12-06 01:58:40` | `cowrie.command.input` |
| `2026-12-06 01:58:40` | `cowrie.command.input` |
| `2026-12-06 01:58:40` | `cowrie.command.input` |
| `2026-12-06 01:58:40` | `cowrie.command.input` |
| `2026-12-06 01:58:40` | `cowrie.command.input` |
| `2026-12-06 01:58:40` | `cowrie.command.input` |
| `2026-12-06 01:58:40` | `cowrie.command.input` |
| `2026-12-06 01:58:40` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `2.57.122[.]209` to AbuseIPDB if not already reported
- [ ] Block `2.57.122[.]209` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-f6fa9f039899

| Field | Detail |
|---|---|
| **Source IP** | `202.139.199[.]93` |
| **First Seen** | 2026-12-06 02:00 |
| **Last Seen** | 2026-12-06 02:00 |
| **Session Duration** | 2s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `echo -e "\x6F\x6B"` |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-06 02:00:00` | `cowrie.session.connect` |
| `2026-12-06 02:00:00` | `cowrie.client.version` |
| `2026-12-06 02:00:00` | `cowrie.client.kex` |
| `2026-12-06 02:00:01` | `cowrie.login.success` |
| `2026-12-06 02:00:02` | `cowrie.session.params` |
| `2026-12-06 02:00:02` | `cowrie.command.input` |
| `2026-12-06 02:00:02` | `cowrie.log.closed` |
| `2026-12-06 02:00:02` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `202.139.199[.]93` to AbuseIPDB if not already reported
- [ ] Block `202.139.199[.]93` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-48ffa8ed8d89

| Field | Detail |
|---|---|
| **Source IP** | `2.57.122[.]209` |
| **First Seen** | 2026-12-06 02:00 |
| **Last Seen** | 2026-12-06 02:00 |
| **Session Duration** | 16s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_a1e56344e224a0694ac076a62606cc54_small_control'"'"' '"'"'check_a1e56344e224a0694ac076a62606cc54'"'"'', printf '\n%s|%s\n' 'check_a1e56344e224a0694ac076a62606cc54_small_control' 'check_a1e56344e224a0694ac076a62606cc54', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_a1e56344e224a0694ac076a62606cc54_small_math'"'"' "$((569*638+27))"', (569*638+27, printf '\n%s|%s\n' 'check_a1e56344e224a0694ac076a62606cc54_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-06 02:00:30` | `cowrie.session.connect` |
| `2026-12-06 02:00:30` | `cowrie.client.version` |
| `2026-12-06 02:00:30` | `cowrie.client.kex` |
| `2026-12-06 02:00:33` | `cowrie.login.success` |
| `2026-12-06 02:00:36` | `cowrie.client.size` |
| `2026-12-06 02:00:37` | `cowrie.session.params` |
| `2026-12-06 02:00:38` | `cowrie.command.input` |
| `2026-12-06 02:00:38` | `cowrie.command.input` |
| `2026-12-06 02:00:38` | `cowrie.command.input` |
| `2026-12-06 02:00:38` | `cowrie.command.input` |
| `2026-12-06 02:00:38` | `cowrie.command.input` |
| `2026-12-06 02:00:38` | `cowrie.command.input` |
| `2026-12-06 02:00:38` | `cowrie.command.input` |
| `2026-12-06 02:00:38` | `cowrie.command.input` |
| `2026-12-06 02:00:38` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `2.57.122[.]209` to AbuseIPDB if not already reported
- [ ] Block `2.57.122[.]209` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-b1bf26276fc7

| Field | Detail |
|---|---|
| **Source IP** | `2.57.122[.]209` |
| **First Seen** | 2026-12-06 02:02 |
| **Last Seen** | 2026-12-06 02:02 |
| **Session Duration** | 12s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_5e7961fc2a9a0c6157afd391cff3e32d_small_control'"'"' '"'"'check_5e7961fc2a9a0c6157afd391cff3e32d'"'"'', printf '\n%s|%s\n' 'check_5e7961fc2a9a0c6157afd391cff3e32d_small_control' 'check_5e7961fc2a9a0c6157afd391cff3e32d', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_5e7961fc2a9a0c6157afd391cff3e32d_small_math'"'"' "$((258*310+33))"', (258*310+33, printf '\n%s|%s\n' 'check_5e7961fc2a9a0c6157afd391cff3e32d_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-06 02:02:21` | `cowrie.session.connect` |
| `2026-12-06 02:02:22` | `cowrie.client.version` |
| `2026-12-06 02:02:22` | `cowrie.client.kex` |
| `2026-12-06 02:02:27` | `cowrie.login.success` |
| `2026-12-06 02:02:28` | `cowrie.client.size` |
| `2026-12-06 02:02:29` | `cowrie.session.params` |
| `2026-12-06 02:02:29` | `cowrie.command.input` |
| `2026-12-06 02:02:29` | `cowrie.command.input` |
| `2026-12-06 02:02:29` | `cowrie.command.input` |
| `2026-12-06 02:02:29` | `cowrie.command.input` |
| `2026-12-06 02:02:29` | `cowrie.command.input` |
| `2026-12-06 02:02:29` | `cowrie.command.input` |
| `2026-12-06 02:02:29` | `cowrie.command.input` |
| `2026-12-06 02:02:29` | `cowrie.command.input` |
| `2026-12-06 02:02:29` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `2.57.122[.]209` to AbuseIPDB if not already reported
- [ ] Block `2.57.122[.]209` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-af332d02723c

| Field | Detail |
|---|---|
| **Source IP** | `78.128.112[.]74` |
| **First Seen** | 2026-12-06 02:03 |
| **Last Seen** | 2026-12-06 02:03 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `echo 'SSH check'` |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-06 02:03:32` | `cowrie.session.connect` |
| `2026-12-06 02:03:32` | `cowrie.client.version` |
| `2026-12-06 02:03:32` | `cowrie.client.kex` |
| `2026-12-06 02:03:33` | `cowrie.login.success` |
| `2026-12-06 02:03:34` | `cowrie.session.params` |
| `2026-12-06 02:03:34` | `cowrie.command.input` |
| `2026-12-06 02:03:35` | `cowrie.log.closed` |
| `2026-12-06 02:03:36` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `78.128.112[.]74` to AbuseIPDB if not already reported
- [ ] Block `78.128.112[.]74` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-63aaa9e22c6c

| Field | Detail |
|---|---|
| **Source IP** | `2.57.122[.]209` |
| **First Seen** | 2026-12-06 02:04 |
| **Last Seen** | 2026-12-06 02:04 |
| **Session Duration** | 12s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_d57642a935e4bee658448ac2bbc12216_small_control'"'"' '"'"'check_d57642a935e4bee658448ac2bbc12216'"'"'', printf '\n%s|%s\n' 'check_d57642a935e4bee658448ac2bbc12216_small_control' 'check_d57642a935e4bee658448ac2bbc12216', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_d57642a935e4bee658448ac2bbc12216_small_math'"'"' "$((809*219+36))"', (809*219+36, printf '\n%s|%s\n' 'check_d57642a935e4bee658448ac2bbc12216_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-06 02:04:18` | `cowrie.session.connect` |
| `2026-12-06 02:04:18` | `cowrie.client.version` |
| `2026-12-06 02:04:18` | `cowrie.client.kex` |
| `2026-12-06 02:04:22` | `cowrie.login.success` |
| `2026-12-06 02:04:24` | `cowrie.client.size` |
| `2026-12-06 02:04:25` | `cowrie.session.params` |
| `2026-12-06 02:04:27` | `cowrie.command.input` |
| `2026-12-06 02:04:27` | `cowrie.command.input` |
| `2026-12-06 02:04:27` | `cowrie.command.input` |
| `2026-12-06 02:04:27` | `cowrie.command.input` |
| `2026-12-06 02:04:27` | `cowrie.command.input` |
| `2026-12-06 02:04:27` | `cowrie.command.input` |
| `2026-12-06 02:04:27` | `cowrie.command.input` |
| `2026-12-06 02:04:27` | `cowrie.command.input` |
| `2026-12-06 02:04:27` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `2.57.122[.]209` to AbuseIPDB if not already reported
- [ ] Block `2.57.122[.]209` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-50b290e21ad2

| Field | Detail |
|---|---|
| **Source IP** | `2.57.122[.]209` |
| **First Seen** | 2026-12-06 02:06 |
| **Last Seen** | 2026-12-06 02:06 |
| **Session Duration** | 16s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_d47626a86656247d5e5a9cdde0dbb6f3_small_control'"'"' '"'"'check_d47626a86656247d5e5a9cdde0dbb6f3'"'"'', printf '\n%s|%s\n' 'check_d47626a86656247d5e5a9cdde0dbb6f3_small_control' 'check_d47626a86656247d5e5a9cdde0dbb6f3', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_d47626a86656247d5e5a9cdde0dbb6f3_small_math'"'"' "$((553*978+71))"', (553*978+71, printf '\n%s|%s\n' 'check_d47626a86656247d5e5a9cdde0dbb6f3_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-06 02:06:12` | `cowrie.session.connect` |
| `2026-12-06 02:06:13` | `cowrie.client.version` |
| `2026-12-06 02:06:13` | `cowrie.client.kex` |
| `2026-12-06 02:06:16` | `cowrie.login.success` |
| `2026-12-06 02:06:18` | `cowrie.client.size` |
| `2026-12-06 02:06:19` | `cowrie.session.params` |
| `2026-12-06 02:06:20` | `cowrie.command.input` |
| `2026-12-06 02:06:20` | `cowrie.command.input` |
| `2026-12-06 02:06:20` | `cowrie.command.input` |
| `2026-12-06 02:06:20` | `cowrie.command.input` |
| `2026-12-06 02:06:20` | `cowrie.command.input` |
| `2026-12-06 02:06:20` | `cowrie.command.input` |
| `2026-12-06 02:06:20` | `cowrie.command.input` |
| `2026-12-06 02:06:20` | `cowrie.command.input` |
| `2026-12-06 02:06:20` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `2.57.122[.]209` to AbuseIPDB if not already reported
- [ ] Block `2.57.122[.]209` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-0d33a8516b91

| Field | Detail |
|---|---|
| **Source IP** | `2.57.122[.]209` |
| **First Seen** | 2026-12-06 02:08 |
| **Last Seen** | 2026-12-06 02:08 |
| **Session Duration** | 12s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_819a1971b62186b5819cff417cce9fac_small_control'"'"' '"'"'check_819a1971b62186b5819cff417cce9fac'"'"'', printf '\n%s|%s\n' 'check_819a1971b62186b5819cff417cce9fac_small_control' 'check_819a1971b62186b5819cff417cce9fac', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_819a1971b62186b5819cff417cce9fac_small_math'"'"' "$((278*568+5))"', (278*568+5, printf '\n%s|%s\n' 'check_819a1971b62186b5819cff417cce9fac_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-06 02:08:04` | `cowrie.session.connect` |
| `2026-12-06 02:08:04` | `cowrie.client.version` |
| `2026-12-06 02:08:04` | `cowrie.client.kex` |
| `2026-12-06 02:08:09` | `cowrie.login.success` |
| `2026-12-06 02:08:11` | `cowrie.client.size` |
| `2026-12-06 02:08:12` | `cowrie.session.params` |
| `2026-12-06 02:08:13` | `cowrie.command.input` |
| `2026-12-06 02:08:13` | `cowrie.command.input` |
| `2026-12-06 02:08:13` | `cowrie.command.input` |
| `2026-12-06 02:08:13` | `cowrie.command.input` |
| `2026-12-06 02:08:13` | `cowrie.command.input` |
| `2026-12-06 02:08:13` | `cowrie.command.input` |
| `2026-12-06 02:08:13` | `cowrie.command.input` |
| `2026-12-06 02:08:13` | `cowrie.command.input` |
| `2026-12-06 02:08:13` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `2.57.122[.]209` to AbuseIPDB if not already reported
- [ ] Block `2.57.122[.]209` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-6850ace634f6

| Field | Detail |
|---|---|
| **Source IP** | `2.57.122[.]209` |
| **First Seen** | 2026-12-06 02:09 |
| **Last Seen** | 2026-12-06 02:10 |
| **Session Duration** | 11s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_1a7ee5533438b6cfa90735ad1578e009_small_control'"'"' '"'"'check_1a7ee5533438b6cfa90735ad1578e009'"'"'', printf '\n%s|%s\n' 'check_1a7ee5533438b6cfa90735ad1578e009_small_control' 'check_1a7ee5533438b6cfa90735ad1578e009', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_1a7ee5533438b6cfa90735ad1578e009_small_math'"'"' "$((801*239+90))"', (801*239+90, printf '\n%s|%s\n' 'check_1a7ee5533438b6cfa90735ad1578e009_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-06 02:09:59` | `cowrie.session.connect` |
| `2026-12-06 02:09:59` | `cowrie.client.version` |
| `2026-12-06 02:10:00` | `cowrie.client.kex` |
| `2026-12-06 02:10:03` | `cowrie.login.success` |
| `2026-12-06 02:10:05` | `cowrie.client.size` |
| `2026-12-06 02:10:06` | `cowrie.session.params` |
| `2026-12-06 02:10:08` | `cowrie.command.input` |
| `2026-12-06 02:10:08` | `cowrie.command.input` |
| `2026-12-06 02:10:08` | `cowrie.command.input` |
| `2026-12-06 02:10:08` | `cowrie.command.input` |
| `2026-12-06 02:10:08` | `cowrie.command.input` |
| `2026-12-06 02:10:08` | `cowrie.command.input` |
| `2026-12-06 02:10:08` | `cowrie.command.input` |
| `2026-12-06 02:10:08` | `cowrie.command.input` |
| `2026-12-06 02:10:08` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `2.57.122[.]209` to AbuseIPDB if not already reported
- [ ] Block `2.57.122[.]209` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-645ad2528245

| Field | Detail |
|---|---|
| **Source IP** | `2.57.122[.]209` |
| **First Seen** | 2026-12-06 02:11 |
| **Last Seen** | 2026-12-06 02:12 |
| **Session Duration** | 10s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_2fde98f37141223c94d2fe27471f573a_small_control'"'"' '"'"'check_2fde98f37141223c94d2fe27471f573a'"'"'', printf '\n%s|%s\n' 'check_2fde98f37141223c94d2fe27471f573a_small_control' 'check_2fde98f37141223c94d2fe27471f573a', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_2fde98f37141223c94d2fe27471f573a_small_math'"'"' "$((291*507+33))"', (291*507+33, printf '\n%s|%s\n' 'check_2fde98f37141223c94d2fe27471f573a_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-06 02:11:52` | `cowrie.session.connect` |
| `2026-12-06 02:11:52` | `cowrie.client.version` |
| `2026-12-06 02:11:52` | `cowrie.client.kex` |
| `2026-12-06 02:11:55` | `cowrie.login.success` |
| `2026-12-06 02:11:57` | `cowrie.client.size` |
| `2026-12-06 02:11:58` | `cowrie.session.params` |
| `2026-12-06 02:11:59` | `cowrie.command.input` |
| `2026-12-06 02:11:59` | `cowrie.command.input` |
| `2026-12-06 02:11:59` | `cowrie.command.input` |
| `2026-12-06 02:11:59` | `cowrie.command.input` |
| `2026-12-06 02:11:59` | `cowrie.command.input` |
| `2026-12-06 02:11:59` | `cowrie.command.input` |
| `2026-12-06 02:11:59` | `cowrie.command.input` |
| `2026-12-06 02:11:59` | `cowrie.command.input` |
| `2026-12-06 02:11:59` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `2.57.122[.]209` to AbuseIPDB if not already reported
- [ ] Block `2.57.122[.]209` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-0e82d6735531

| Field | Detail |
|---|---|
| **Source IP** | `65.49.1[.]192` |
| **First Seen** | 2026-12-06 02:12 |
| **Last Seen** | 2026-12-06 02:12 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/109.0.0[.]0 Safari/537.36 Edg/109.0.1518.70, Accept: */*, Accept-Encoding: gzip` |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-06 02:12:24` | `cowrie.session.connect` |
| `2026-12-06 02:12:24` | `cowrie.login.success` |
| `2026-12-06 02:12:25` | `cowrie.session.params` |
| `2026-12-06 02:12:25` | `cowrie.command.input` |
| `2026-12-06 02:12:25` | `cowrie.command.input` |
| `2026-12-06 02:12:25` | `cowrie.command.failed` |
| `2026-12-06 02:12:25` | `cowrie.command.input` |
| `2026-12-06 02:12:25` | `cowrie.command.failed` |
| `2026-12-06 02:12:25` | `cowrie.command.input` |
| `2026-12-06 02:12:25` | `cowrie.log.closed` |
| `2026-12-06 02:12:25` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `65.49.1[.]192` to AbuseIPDB if not already reported
- [ ] Block `65.49.1[.]192` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-951ece0e4797

| Field | Detail |
|---|---|
| **Source IP** | `2.57.122[.]209` |
| **First Seen** | 2026-12-06 02:13 |
| **Last Seen** | 2026-12-06 02:13 |
| **Session Duration** | 14s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_48718208c21f77630bd67936e04b826e_small_control'"'"' '"'"'check_48718208c21f77630bd67936e04b826e'"'"'', printf '\n%s|%s\n' 'check_48718208c21f77630bd67936e04b826e_small_control' 'check_48718208c21f77630bd67936e04b826e', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_48718208c21f77630bd67936e04b826e_small_math'"'"' "$((600*586+19))"', (600*586+19, printf '\n%s|%s\n' 'check_48718208c21f77630bd67936e04b826e_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-06 02:13:44` | `cowrie.session.connect` |
| `2026-12-06 02:13:45` | `cowrie.client.version` |
| `2026-12-06 02:13:45` | `cowrie.client.kex` |
| `2026-12-06 02:13:51` | `cowrie.login.success` |
| `2026-12-06 02:13:54` | `cowrie.client.size` |
| `2026-12-06 02:13:54` | `cowrie.session.params` |
| `2026-12-06 02:13:55` | `cowrie.command.input` |
| `2026-12-06 02:13:55` | `cowrie.command.input` |
| `2026-12-06 02:13:55` | `cowrie.command.input` |
| `2026-12-06 02:13:55` | `cowrie.command.input` |
| `2026-12-06 02:13:55` | `cowrie.command.input` |
| `2026-12-06 02:13:55` | `cowrie.command.input` |
| `2026-12-06 02:13:55` | `cowrie.command.input` |
| `2026-12-06 02:13:55` | `cowrie.command.input` |
| `2026-12-06 02:13:55` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `2.57.122[.]209` to AbuseIPDB if not already reported
- [ ] Block `2.57.122[.]209` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-93ad97ab89bf

| Field | Detail |
|---|---|
| **Source IP** | `2.57.122[.]209` |
| **First Seen** | 2026-12-06 02:15 |
| **Last Seen** | 2026-12-06 02:15 |
| **Session Duration** | 16s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_e67fe9ff0a8d2921db9ef79b4316ede9_small_control'"'"' '"'"'check_e67fe9ff0a8d2921db9ef79b4316ede9'"'"'', printf '\n%s|%s\n' 'check_e67fe9ff0a8d2921db9ef79b4316ede9_small_control' 'check_e67fe9ff0a8d2921db9ef79b4316ede9', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_e67fe9ff0a8d2921db9ef79b4316ede9_small_math'"'"' "$((185*444+32))"', (185*444+32, printf '\n%s|%s\n' 'check_e67fe9ff0a8d2921db9ef79b4316ede9_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-06 02:15:38` | `cowrie.session.connect` |
| `2026-12-06 02:15:38` | `cowrie.client.version` |
| `2026-12-06 02:15:39` | `cowrie.client.kex` |
| `2026-12-06 02:15:42` | `cowrie.login.success` |
| `2026-12-06 02:15:45` | `cowrie.client.size` |
| `2026-12-06 02:15:45` | `cowrie.session.params` |
| `2026-12-06 02:15:47` | `cowrie.command.input` |
| `2026-12-06 02:15:47` | `cowrie.command.input` |
| `2026-12-06 02:15:47` | `cowrie.command.input` |
| `2026-12-06 02:15:47` | `cowrie.command.input` |
| `2026-12-06 02:15:47` | `cowrie.command.input` |
| `2026-12-06 02:15:47` | `cowrie.command.input` |
| `2026-12-06 02:15:47` | `cowrie.command.input` |
| `2026-12-06 02:15:47` | `cowrie.command.input` |
| `2026-12-06 02:15:47` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `2.57.122[.]209` to AbuseIPDB if not already reported
- [ ] Block `2.57.122[.]209` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-e3475bbc0f2d

| Field | Detail |
|---|---|
| **Source IP** | `2.57.122[.]209` |
| **First Seen** | 2026-12-06 02:17 |
| **Last Seen** | 2026-12-06 02:17 |
| **Session Duration** | 11s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_1fca21319068f71b68e3569eda0c535e_small_control'"'"' '"'"'check_1fca21319068f71b68e3569eda0c535e'"'"'', printf '\n%s|%s\n' 'check_1fca21319068f71b68e3569eda0c535e_small_control' 'check_1fca21319068f71b68e3569eda0c535e', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_1fca21319068f71b68e3569eda0c535e_small_math'"'"' "$((163*570+88))"', (163*570+88, printf '\n%s|%s\n' 'check_1fca21319068f71b68e3569eda0c535e_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-06 02:17:34` | `cowrie.session.connect` |
| `2026-12-06 02:17:35` | `cowrie.client.version` |
| `2026-12-06 02:17:35` | `cowrie.client.kex` |
| `2026-12-06 02:17:38` | `cowrie.login.success` |
| `2026-12-06 02:17:40` | `cowrie.client.size` |
| `2026-12-06 02:17:41` | `cowrie.session.params` |
| `2026-12-06 02:17:42` | `cowrie.command.input` |
| `2026-12-06 02:17:42` | `cowrie.command.input` |
| `2026-12-06 02:17:42` | `cowrie.command.input` |
| `2026-12-06 02:17:42` | `cowrie.command.input` |
| `2026-12-06 02:17:42` | `cowrie.command.input` |
| `2026-12-06 02:17:42` | `cowrie.command.input` |
| `2026-12-06 02:17:42` | `cowrie.command.input` |
| `2026-12-06 02:17:42` | `cowrie.command.input` |
| `2026-12-06 02:17:42` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `2.57.122[.]209` to AbuseIPDB if not already reported
- [ ] Block `2.57.122[.]209` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-a843ff26b822

| Field | Detail |
|---|---|
| **Source IP** | `2.57.122[.]209` |
| **First Seen** | 2026-12-06 02:19 |
| **Last Seen** | 2026-12-06 02:19 |
| **Session Duration** | 12s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_0057b7ad7aa3399e6210badd427d4360_small_control'"'"' '"'"'check_0057b7ad7aa3399e6210badd427d4360'"'"'', printf '\n%s|%s\n' 'check_0057b7ad7aa3399e6210badd427d4360_small_control' 'check_0057b7ad7aa3399e6210badd427d4360', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_0057b7ad7aa3399e6210badd427d4360_small_math'"'"' "$((88*445+88))"', (88*445+88, printf '\n%s|%s\n' 'check_0057b7ad7aa3399e6210badd427d4360_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-06 02:19:29` | `cowrie.session.connect` |
| `2026-12-06 02:19:29` | `cowrie.client.version` |
| `2026-12-06 02:19:30` | `cowrie.client.kex` |
| `2026-12-06 02:19:34` | `cowrie.login.success` |
| `2026-12-06 02:19:36` | `cowrie.client.size` |
| `2026-12-06 02:19:37` | `cowrie.session.params` |
| `2026-12-06 02:19:38` | `cowrie.command.input` |
| `2026-12-06 02:19:38` | `cowrie.command.input` |
| `2026-12-06 02:19:38` | `cowrie.command.input` |
| `2026-12-06 02:19:38` | `cowrie.command.input` |
| `2026-12-06 02:19:38` | `cowrie.command.input` |
| `2026-12-06 02:19:38` | `cowrie.command.input` |
| `2026-12-06 02:19:38` | `cowrie.command.input` |
| `2026-12-06 02:19:38` | `cowrie.command.input` |
| `2026-12-06 02:19:38` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `2.57.122[.]209` to AbuseIPDB if not already reported
- [ ] Block `2.57.122[.]209` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-7061219f5309

| Field | Detail |
|---|---|
| **Source IP** | `2.57.122[.]209` |
| **First Seen** | 2026-12-06 02:21 |
| **Last Seen** | 2026-12-06 02:21 |
| **Session Duration** | 15s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_7fbdaf0512739f045818ab7d172b72fd_small_control'"'"' '"'"'check_7fbdaf0512739f045818ab7d172b72fd'"'"'', printf '\n%s|%s\n' 'check_7fbdaf0512739f045818ab7d172b72fd_small_control' 'check_7fbdaf0512739f045818ab7d172b72fd', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_7fbdaf0512739f045818ab7d172b72fd_small_math'"'"' "$((798*211+13))"', (798*211+13, printf '\n%s|%s\n' 'check_7fbdaf0512739f045818ab7d172b72fd_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-06 02:21:23` | `cowrie.session.connect` |
| `2026-12-06 02:21:23` | `cowrie.client.version` |
| `2026-12-06 02:21:23` | `cowrie.client.kex` |
| `2026-12-06 02:21:27` | `cowrie.login.success` |
| `2026-12-06 02:21:30` | `cowrie.client.size` |
| `2026-12-06 02:21:31` | `cowrie.session.params` |
| `2026-12-06 02:21:32` | `cowrie.command.input` |
| `2026-12-06 02:21:32` | `cowrie.command.input` |
| `2026-12-06 02:21:32` | `cowrie.command.input` |
| `2026-12-06 02:21:32` | `cowrie.command.input` |
| `2026-12-06 02:21:32` | `cowrie.command.input` |
| `2026-12-06 02:21:32` | `cowrie.command.input` |
| `2026-12-06 02:21:32` | `cowrie.command.input` |
| `2026-12-06 02:21:32` | `cowrie.command.input` |
| `2026-12-06 02:21:32` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `2.57.122[.]209` to AbuseIPDB if not already reported
- [ ] Block `2.57.122[.]209` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-5b93301d6f43

| Field | Detail |
|---|---|
| **Source IP** | `2.57.122[.]209` |
| **First Seen** | 2026-12-06 02:25 |
| **Last Seen** | 2026-12-06 02:25 |
| **Session Duration** | 14s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_347c547d46f2f584f970fdaa8a461e70_small_control'"'"' '"'"'check_347c547d46f2f584f970fdaa8a461e70'"'"'', printf '\n%s|%s\n' 'check_347c547d46f2f584f970fdaa8a461e70_small_control' 'check_347c547d46f2f584f970fdaa8a461e70', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_347c547d46f2f584f970fdaa8a461e70_small_math'"'"' "$((476*819+51))"', (476*819+51, printf '\n%s|%s\n' 'check_347c547d46f2f584f970fdaa8a461e70_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-06 02:25:03` | `cowrie.session.connect` |
| `2026-12-06 02:25:04` | `cowrie.client.version` |
| `2026-12-06 02:25:04` | `cowrie.client.kex` |
| `2026-12-06 02:25:08` | `cowrie.login.success` |
| `2026-12-06 02:25:10` | `cowrie.client.size` |
| `2026-12-06 02:25:11` | `cowrie.session.params` |
| `2026-12-06 02:25:12` | `cowrie.command.input` |
| `2026-12-06 02:25:12` | `cowrie.command.input` |
| `2026-12-06 02:25:12` | `cowrie.command.input` |
| `2026-12-06 02:25:12` | `cowrie.command.input` |
| `2026-12-06 02:25:12` | `cowrie.command.input` |
| `2026-12-06 02:25:12` | `cowrie.command.input` |
| `2026-12-06 02:25:12` | `cowrie.command.input` |
| `2026-12-06 02:25:12` | `cowrie.command.input` |
| `2026-12-06 02:25:12` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `2.57.122[.]209` to AbuseIPDB if not already reported
- [ ] Block `2.57.122[.]209` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-55e73e831fe4

| Field | Detail |
|---|---|
| **Source IP** | `2.57.122[.]209` |
| **First Seen** | 2026-12-06 02:26 |
| **Last Seen** | 2026-12-06 02:27 |
| **Session Duration** | 12s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_0a52057d0599b049d47c2fe61b16264c_small_control'"'"' '"'"'check_0a52057d0599b049d47c2fe61b16264c'"'"'', printf '\n%s|%s\n' 'check_0a52057d0599b049d47c2fe61b16264c_small_control' 'check_0a52057d0599b049d47c2fe61b16264c', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_0a52057d0599b049d47c2fe61b16264c_small_math'"'"' "$((649*415+24))"', (649*415+24, printf '\n%s|%s\n' 'check_0a52057d0599b049d47c2fe61b16264c_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-06 02:26:55` | `cowrie.session.connect` |
| `2026-12-06 02:26:56` | `cowrie.client.version` |
| `2026-12-06 02:26:56` | `cowrie.client.kex` |
| `2026-12-06 02:27:00` | `cowrie.login.success` |
| `2026-12-06 02:27:02` | `cowrie.client.size` |
| `2026-12-06 02:27:03` | `cowrie.session.params` |
| `2026-12-06 02:27:04` | `cowrie.command.input` |
| `2026-12-06 02:27:04` | `cowrie.command.input` |
| `2026-12-06 02:27:04` | `cowrie.command.input` |
| `2026-12-06 02:27:04` | `cowrie.command.input` |
| `2026-12-06 02:27:04` | `cowrie.command.input` |
| `2026-12-06 02:27:04` | `cowrie.command.input` |
| `2026-12-06 02:27:04` | `cowrie.command.input` |
| `2026-12-06 02:27:04` | `cowrie.command.input` |
| `2026-12-06 02:27:04` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `2.57.122[.]209` to AbuseIPDB if not already reported
- [ ] Block `2.57.122[.]209` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-e7f573a8bbb6

| Field | Detail |
|---|---|
| **Source IP** | `2.57.122[.]209` |
| **First Seen** | 2026-12-06 02:28 |
| **Last Seen** | 2026-12-06 02:28 |
| **Session Duration** | 11s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_48ffd4a36adfb5d3d22df21ec2cc0c05_small_control'"'"' '"'"'check_48ffd4a36adfb5d3d22df21ec2cc0c05'"'"'', printf '\n%s|%s\n' 'check_48ffd4a36adfb5d3d22df21ec2cc0c05_small_control' 'check_48ffd4a36adfb5d3d22df21ec2cc0c05', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_48ffd4a36adfb5d3d22df21ec2cc0c05_small_math'"'"' "$((742*922+64))"', (742*922+64, printf '\n%s|%s\n' 'check_48ffd4a36adfb5d3d22df21ec2cc0c05_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-06 02:28:47` | `cowrie.session.connect` |
| `2026-12-06 02:28:48` | `cowrie.client.version` |
| `2026-12-06 02:28:48` | `cowrie.client.kex` |
| `2026-12-06 02:28:51` | `cowrie.login.success` |
| `2026-12-06 02:28:53` | `cowrie.client.size` |
| `2026-12-06 02:28:54` | `cowrie.session.params` |
| `2026-12-06 02:28:55` | `cowrie.command.input` |
| `2026-12-06 02:28:55` | `cowrie.command.input` |
| `2026-12-06 02:28:55` | `cowrie.command.input` |
| `2026-12-06 02:28:55` | `cowrie.command.input` |
| `2026-12-06 02:28:55` | `cowrie.command.input` |
| `2026-12-06 02:28:55` | `cowrie.command.input` |
| `2026-12-06 02:28:55` | `cowrie.command.input` |
| `2026-12-06 02:28:55` | `cowrie.command.input` |
| `2026-12-06 02:28:55` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `2.57.122[.]209` to AbuseIPDB if not already reported
- [ ] Block `2.57.122[.]209` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-52662ae3464f

| Field | Detail |
|---|---|
| **Source IP** | `4.210.91[.]174` |
| **First Seen** | 2026-12-06 02:40 |
| **Last Seen** | 2026-12-06 02:40 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-06 02:40:13` | `cowrie.session.connect` |
| `2026-12-06 02:40:13` | `cowrie.client.version` |
| `2026-12-06 02:40:13` | `cowrie.client.kex` |
| `2026-12-06 02:40:13` | `cowrie.login.success` |
| `2026-12-06 02:40:14` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `4.210.91[.]174` to AbuseIPDB if not already reported
- [ ] Block `4.210.91[.]174` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### Additional priority cases (2) — compact view

| Case | Severity | Source IP | First Seen | Auth | Cmds | DL | TTPs |
|---|---|---|---|---|---|---|---|
| IR-76000764a7ac | HIGH | `202.152.201[.]166` | 2026-12-06 02:45 | Y | 0 | 0 | `T1078 · T1592` |
| IR-9696f66a4865 | HIGH | `202.139.199[.]93` | 2026-12-06 02:55 | Y | 0 | 0 | `T1078 · T1592` |

---

## 📡 Reconnaissance Activity — Grouped by Source IP

> Repeated connect/close sessions with no auth success, commands, or downloads.
> Grouped within a 120-minute window per IP to reduce noise.

| IP | Sessions | First Seen | Last Seen | Duration | Login Attempts | TTPs | Severity |
|---|---|---|---|---|---|---|---|
| `70.32.86[.]195` | **2** | 2026-12-06 01:59 | 2026-12-06 02:26 | 2m | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]120` | **2** | 2026-12-06 01:57 | 2026-12-06 02:33 | 0m | 0 | `T1592` | 🟢 LOW |
| `101.126.53[.]14` | 1 | 2026-12-06 02:04 | 2026-12-06 02:06 | 120s | 0 | `T1592` | 🟢 LOW |
| `106.54.34[.]13` | 1 | 2026-12-06 02:06 | 2026-12-06 02:08 | 120s | 0 | `T1592` | 🟢 LOW |
| `195.96.139[.]146` | 1 | 2026-12-06 02:29 | 2026-12-06 02:29 | 1s | 0 | `T1592` | 🟢 LOW |
| `2.57.122[.]209` | 1 | 2026-12-06 02:23 | 2026-12-06 02:23 | 4s | 1 | `T1110.001 · T1592` | 🟢 LOW |
| `202.152.201[.]166` | 1 | 2026-12-06 02:45 | 2026-12-06 02:45 | 0s | 0 | `T1592` | 🟢 LOW |
| `27.219.55[.]144` | 1 | 2026-12-06 02:48 | 2026-12-06 02:48 | 13s | 0 | `T1592` | 🟢 LOW |
| `4.210.91[.]174` | 1 | 2026-12-06 02:40 | 2026-12-06 02:40 | 0s | 0 | `T1592` | 🟢 LOW |
| `45.198.224[.]75` | 1 | 2026-12-06 02:38 | 2026-12-06 02:39 | 46s | 0 | `T1592` | 🟢 LOW |
| `78.128.112[.]74` | 1 | 2026-12-06 02:03 | 2026-12-06 02:03 | 6s | 0 | `T1592` | 🟢 LOW |
| `94.131.219[.]238` | 1 | 2026-12-06 02:24 | 2026-12-06 02:24 | 0s | 0 | `T1592` | 🟢 LOW |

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
| `70.32.86[.]195` | US | GoDaddy.com, LLC | **100** ⚠️ | 50 |
| `176.53.159[.]196` | PL | BearShield Technologies S.R.O. | **100** ⚠️ | 50 |
| `94.131.219[.]238` | UA | LLC NAKNET | **100** ⚠️ | 8 |
| `195.178.110[.]204` | NL | TECHOFF SRV LIMITED | **100** ⚠️ | 50 |
| `195.96.139[.]146` | GB | Driftnet Ltd | **100** ⚠️ | 16 |
| `2.57.122[.]209` | RO | TECHOFF SRV LIMITED | **100** ⚠️ | 50 |
| `27.219.55[.]144` | CN | China Unicom Shandong province network | **100** ⚠️ | 10 |
| `45.198.224[.]75` | CA | VPSVAULT.HOST LTD | **100** ⚠️ | 25 |
| `78.128.112[.]74` | BG | Lir.bg EOOD | **100** ⚠️ | 0 |

---

## 🎯 Top TTPs Observed (MITRE ATT&CK)

| TTP ID | Count |
|---|---|
| [T1592](https://attack.mitre.org/techniques/T1592) | 29 |
| [T1078](https://attack.mitre.org/techniques/T1078) | 27 |
| [T1059.004](https://attack.mitre.org/techniques/T1059/004) | 18 |
| [T1110.001](https://attack.mitre.org/techniques/T1110/001) | 1 |

---

## 🔕 False Positive Summary (6 filtered)

| Reason | Count |
|---|---|
| AbuseIPDB score 0 below threshold 25 | 3 |
| AbuseIPDB score 13 below threshold 25 | 1 |
| AbuseIPDB score 19 below threshold 25 | 1 |
| AbuseIPDB score 24 below threshold 25 | 1 |

> FP threshold: AbuseIPDB score < 25. Known scanner ISPs auto-filtered.

---

## ⚙️ Pipeline Health

| Tool | Role | Status |
|---|---|---|
| Tool 05  | Network Monitor (port 2222) | ✅ HEALTHY |
| Tool 26  | Incident Timeline Generator | ✅ 47 cases |
| Tool 34  | Credential Extractor        | ✅ 1417 attempts |
| Tool 35  | SSH Fingerprint Aggregator  | ✅ 7 fingerprints |
| Tool 36  | Command Clustering          | ✅ 21 clusters |
| Tool 27  | Threat Intel Feeder         | ✅ 22 IPs enriched |
| Tool 29  | False Positive Tracker      | ✅ 6 filtered (12.8%) |
| Tool 30  | Metric Exporter             | ✅ stats.json written |
| Tool 30b | ASN Clustering              | ✅ 13 ASNs |
| Tool 31  | Malware Analyzer            | ✅ 49 files |
| Tool 33  | YARA Classifier             | ✅ 39 classified |
| Tool 28  | SOC Handover Report         | ✅ This report (v2.2) |

> **Report grouping:** 27 priority case(s) shown individually · 12 recon entry/entries in table (2 group(s) consolidating 4 session(s)).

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
_Report time: 2026-12-06T04:43:28Z_
