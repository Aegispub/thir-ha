# 🛡 THIR · SOC Shift Handover Report

| Field | Value |
|---|---|
| **Report Date** | 2026-12-11 |
| **Generated At** | 2026-12-11T04:57:49Z |
| **Shift Time** | 04:57 UTC |
| **Honeypot Status** | ✅ HEALTHY |
| **Source** | Cowrie SSH Honeypot · Oracle Cloud HA · Port 2222 |

---

## 📊 Executive Summary

| Metric | Value |
|---|---|
| Total Sessions Captured | **61** |
| Confirmed Threats | **52** |
| False Positives Filtered | **9** (14.8%) |
| Unique Attacker IPs | **41** |
| Countries of Origin | **15** |
| High Severity Cases | **30** |
| Medium Severity Cases | **1** |
| Low Severity Cases | **30** |
| Malware Samples Analyzed | **9** HIGH · **26** MED · 0 empty upload attempt(s) |

---

## 🔑 Credential Intelligence

| Metric | Value |
|---|---|
| Total Auth Attempts | **121** |
| Unique Credential Pairs | **105** |
| Unique Usernames | **94** |
| Unique Passwords | **103** |
| Successful Auth Pairs | **113** |

**Top Usernames:**

| Username | Attempts |
|---|---|
| `admin` | 6 |
| `support` | 6 |
| `Sujan` | 6 |
| `root` | 5 |
| `lghkel	` | 5 |

**Top Passwords:**

| Password | Attempts |
|---|---|
| `support` | 6 |
| `masGdokM1` | 6 |
| `zpz}ld	` | 5 |
| `admin` | 3 |
| `Host: 129.80.119.236:23` | 3 |

**Top Credential Pairs:**

| Username | Password | Attempts |
|---|---|---|
| `support` | `support` | 6 |
| `Sujan` | `masGdokM1` | 6 |
| `lghkel	` | `zpz}ld	` | 5 |
| `admin` | `admin` | 3 |
| `michael` | `michael123` | 1 |

**⚠️ Successful Auth Pairs (Priority — cross-reference with IR cases):**

| Username | Password | Source IP | Timestamp |
|---|---|---|---|
| `michael` | `michael123` | `193.47.62.152` | 2026-12-11T02:25:03 |
| `admin` | `abc123` | `195.178.110.228` | 2026-12-11T02:25:25 |
| `admin` | `admin` | `195.178.110.228` | 2026-12-11T02:26:48 |
| `amanda` | `amanda123` | `193.47.62.152` | 2026-12-11T02:27:07 |
| `admin` | `admin123` | `195.178.110.228` | 2026-12-11T02:28:11 |
| `robert` | `robert123` | `193.47.62.152` | 2026-12-11T02:29:11 |
| `admin` | `passw0rd` | `195.178.110.228` | 2026-12-11T02:29:32 |
| `support` | `support` | `176.53.159.196` | 2026-12-11T02:30:33 |
| `john` | `john123` | `193.47.62.152` | 2026-12-11T02:31:05 |
| `david` | `david123` | `193.47.62.152` | 2026-12-11T02:32:56 |
| `william` | `william123` | `193.47.62.152` | 2026-12-11T02:34:51 |
| `richard` | `richard123` | `193.47.62.152` | 2026-12-11T02:36:43 |
| `user` | `adminpass!` | `78.128.112.74` | 2026-12-11T02:37:22 |
| `user` | `admin1!` | `78.128.112.74` | 2026-12-11T02:37:22 |
| `mary` | `mary123` | `193.47.62.152` | 2026-12-11T02:38:32 |
| `joseph` | `joseph123` | `193.47.62.152` | 2026-12-11T02:40:32 |
| `thomas` | `thomas123` | `193.47.62.152` | 2026-12-11T02:42:34 |
| `Sujan` | `masGdokM1` | `80.94.95.118` | 2026-12-11T02:42:48 |
| `Sujan` | `masGdokM1` | `77.90.185.29` | 2026-12-11T02:42:59 |
| `Sujan` | `masGdokM1` | `10.0.0.73` | 2026-12-11T02:43:57 |
_… 93 more successful pair(s) in credentials.json_

---

## 🖥 SSH Fingerprint Intelligence

| Metric | Value |
|---|---|
| Total Sessions Parsed | **61** |
| Sessions with Fingerprint | **14** |
| Unique HASSH Fingerprints | **14** |

**Client Family Distribution:**

| Client Family | Sessions |
|---|---|
| Go SSH scanner | 25 |
| OpenSSH | 2 |
| Unknown | 2 |
| AsyncSSH (Python) | 1 |
| Nmap scanner | 1 |

**⚠️ Botnet/Scanner KEX Signatures Detected:**

| HASSH | Signature | Sessions | IPs |
|---|---|---|---|
| `16443846184e...` | Generic scanner | 8 | 6 |
| `2ec37a7cc8da...` | Mirai/variant | 4 | 1 |
| `7d01d047ace6...` | Mirai/variant | 4 | 3 |
| `e54ef3ec27fe...` | Generic scanner | 2 | 2 |
| `b7ecb387a4d7...` | Generic scanner | 2 | 2 |

**Top Fingerprints:**

| HASSH | Client | Sessions | IPs | Botnet Sig |
|---|---|---|---|---|
| `16443846184e...` | Go SSH scanner | 8 | 6 | Generic scanner |
| `2ec37a7cc8da...` | Go SSH scanner | 4 | 1 | Mirai/variant |
| `7d01d047ace6...` | Go SSH scanner | 4 | 3 | Mirai/variant |
| `95420f9d932d...` | OpenSSH | 2 | 2 | — |
| `e54ef3ec27fe...` | Go SSH scanner | 2 | 2 | Generic scanner |
| `b7ecb387a4d7...` | Unknown | 2 | 2 | Generic scanner |
| `39810c8bc443...` | Go SSH scanner | 2 | 2 | Mirai/variant |
| `eff4c24daffc...` | Go SSH scanner | 1 | 1 | Modern SSH client |

---

## 🌐 ASN Cluster Intelligence

| Metric | Value |
|---|---|
| Total IPs Analysed | **41** |
| Unique ASNs | **18** |
| High-Risk ASNs | **12** |
| Anon Infrastructure ASNs | **0** |

**Top Attack ASNs:**

| ASN | Provider | IPs | Risk |
|---|---|---|---|
| `AS0` |  | 15 | HIGH |
| `AS398324` | Censys, Inc. | 4 | HIGH |
| `AS15169` | Google LLC | 4 | HIGH |
| `AS14061` | DigitalOcean, LLC | 2 | HIGH |
| `AS6939` | Hurricane Electric LLC | 2 | HIGH |
| `AS4766` | Korea Telecom | 2 | HIGH |
| `AS132199` | Globe Telecom Inc. | 1 | LOW |
| `AS137718` | Beijing Volcano Engine Technology Co., Ltd. | 1 | HIGH |

---

---

## 🚨 Priority Cases — Immediate Attention (30)

> Cases with auth success, command execution, or file downloads.
> Each requires individual review. Never grouped.

### 🔴 HIGH · IR-1a017efc2d77

| Field | Detail |
|---|---|
| **Source IP** | `193.47.62[.]152` |
| **First Seen** | 2026-12-11 02:25 |
| **Last Seen** | 2026-12-11 02:25 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `/bin/./uname -s -v -n -r -m` |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-11 02:25:03` | `cowrie.session.connect` |
| `2026-12-11 02:25:03` | `cowrie.client.version` |
| `2026-12-11 02:25:03` | `cowrie.client.kex` |
| `2026-12-11 02:25:03` | `cowrie.login.success` |
| `2026-12-11 02:25:04` | `cowrie.session.params` |
| `2026-12-11 02:25:04` | `cowrie.command.input` |
| `2026-12-11 02:25:04` | `cowrie.log.closed` |
| `2026-12-11 02:25:04` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `193.47.62[.]152` to AbuseIPDB if not already reported
- [ ] Block `193.47.62[.]152` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-dcc20d889cff

| Field | Detail |
|---|---|
| **Source IP** | `195.178.110[.]228` |
| **First Seen** | 2026-12-11 02:25 |
| **Last Seen** | 2026-12-11 02:25 |
| **Session Duration** | 9s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_7b661f610b77064959c00b588ce80bed_small_control'"'"' '"'"'check_7b661f610b77064959c00b588ce80bed'"'"'', printf '\n%s|%s\n' 'check_7b661f610b77064959c00b588ce80bed_small_control' 'check_7b661f610b77064959c00b588ce80bed', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_7b661f610b77064959c00b588ce80bed_small_math'"'"' "$((684*106+66))"', (684*106+66, printf '\n%s|%s\n' 'check_7b661f610b77064959c00b588ce80bed_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-11 02:25:21` | `cowrie.session.connect` |
| `2026-12-11 02:25:21` | `cowrie.client.version` |
| `2026-12-11 02:25:21` | `cowrie.client.kex` |
| `2026-12-11 02:25:25` | `cowrie.login.success` |
| `2026-12-11 02:25:27` | `cowrie.client.size` |
| `2026-12-11 02:25:27` | `cowrie.session.params` |
| `2026-12-11 02:25:28` | `cowrie.command.input` |
| `2026-12-11 02:25:28` | `cowrie.command.input` |
| `2026-12-11 02:25:28` | `cowrie.command.input` |
| `2026-12-11 02:25:28` | `cowrie.command.input` |
| `2026-12-11 02:25:28` | `cowrie.command.input` |
| `2026-12-11 02:25:28` | `cowrie.command.input` |
| `2026-12-11 02:25:28` | `cowrie.command.input` |
| `2026-12-11 02:25:28` | `cowrie.command.input` |
| `2026-12-11 02:25:28` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `195.178.110[.]228` to AbuseIPDB if not already reported
- [ ] Block `195.178.110[.]228` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-75d6fe1c7f70

| Field | Detail |
|---|---|
| **Source IP** | `195.178.110[.]228` |
| **First Seen** | 2026-12-11 02:26 |
| **Last Seen** | 2026-12-11 02:26 |
| **Session Duration** | 9s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_bb847f7db798e0f1ef9d31f26e4c52fb_small_control'"'"' '"'"'check_bb847f7db798e0f1ef9d31f26e4c52fb'"'"'', printf '\n%s|%s\n' 'check_bb847f7db798e0f1ef9d31f26e4c52fb_small_control' 'check_bb847f7db798e0f1ef9d31f26e4c52fb', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_bb847f7db798e0f1ef9d31f26e4c52fb_small_math'"'"' "$((149*926+87))"', (149*926+87, printf '\n%s|%s\n' 'check_bb847f7db798e0f1ef9d31f26e4c52fb_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-11 02:26:44` | `cowrie.session.connect` |
| `2026-12-11 02:26:45` | `cowrie.client.version` |
| `2026-12-11 02:26:45` | `cowrie.client.kex` |
| `2026-12-11 02:26:48` | `cowrie.login.success` |
| `2026-12-11 02:26:50` | `cowrie.client.size` |
| `2026-12-11 02:26:50` | `cowrie.session.params` |
| `2026-12-11 02:26:51` | `cowrie.command.input` |
| `2026-12-11 02:26:51` | `cowrie.command.input` |
| `2026-12-11 02:26:51` | `cowrie.command.input` |
| `2026-12-11 02:26:51` | `cowrie.command.input` |
| `2026-12-11 02:26:51` | `cowrie.command.input` |
| `2026-12-11 02:26:51` | `cowrie.command.input` |
| `2026-12-11 02:26:51` | `cowrie.command.input` |
| `2026-12-11 02:26:51` | `cowrie.command.input` |
| `2026-12-11 02:26:51` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `195.178.110[.]228` to AbuseIPDB if not already reported
- [ ] Block `195.178.110[.]228` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-7cfd8b148e51

| Field | Detail |
|---|---|
| **Source IP** | `195.178.110[.]228` |
| **First Seen** | 2026-12-11 02:28 |
| **Last Seen** | 2026-12-11 02:28 |
| **Session Duration** | 10s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_397b900b0b3075ac7661f823a49eab03_small_control'"'"' '"'"'check_397b900b0b3075ac7661f823a49eab03'"'"'', printf '\n%s|%s\n' 'check_397b900b0b3075ac7661f823a49eab03_small_control' 'check_397b900b0b3075ac7661f823a49eab03', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_397b900b0b3075ac7661f823a49eab03_small_math'"'"' "$((758*209+69))"', (758*209+69, printf '\n%s|%s\n' 'check_397b900b0b3075ac7661f823a49eab03_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-11 02:28:07` | `cowrie.session.connect` |
| `2026-12-11 02:28:08` | `cowrie.client.version` |
| `2026-12-11 02:28:08` | `cowrie.client.kex` |
| `2026-12-11 02:28:11` | `cowrie.login.success` |
| `2026-12-11 02:28:13` | `cowrie.client.size` |
| `2026-12-11 02:28:14` | `cowrie.session.params` |
| `2026-12-11 02:28:15` | `cowrie.command.input` |
| `2026-12-11 02:28:15` | `cowrie.command.input` |
| `2026-12-11 02:28:15` | `cowrie.command.input` |
| `2026-12-11 02:28:15` | `cowrie.command.input` |
| `2026-12-11 02:28:15` | `cowrie.command.input` |
| `2026-12-11 02:28:15` | `cowrie.command.input` |
| `2026-12-11 02:28:15` | `cowrie.command.input` |
| `2026-12-11 02:28:15` | `cowrie.command.input` |
| `2026-12-11 02:28:15` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `195.178.110[.]228` to AbuseIPDB if not already reported
- [ ] Block `195.178.110[.]228` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-02152dceeede

| Field | Detail |
|---|---|
| **Source IP** | `195.178.110[.]228` |
| **First Seen** | 2026-12-11 02:29 |
| **Last Seen** | 2026-12-11 02:29 |
| **Session Duration** | 9s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_fe312b7a5fd6c6475d533b08b118e3aa_small_control'"'"' '"'"'check_fe312b7a5fd6c6475d533b08b118e3aa'"'"'', printf '\n%s|%s\n' 'check_fe312b7a5fd6c6475d533b08b118e3aa_small_control' 'check_fe312b7a5fd6c6475d533b08b118e3aa', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_fe312b7a5fd6c6475d533b08b118e3aa_small_math'"'"' "$((269*230+84))"', (269*230+84, printf '\n%s|%s\n' 'check_fe312b7a5fd6c6475d533b08b118e3aa_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-11 02:29:28` | `cowrie.session.connect` |
| `2026-12-11 02:29:29` | `cowrie.client.version` |
| `2026-12-11 02:29:29` | `cowrie.client.kex` |
| `2026-12-11 02:29:32` | `cowrie.login.success` |
| `2026-12-11 02:29:34` | `cowrie.client.size` |
| `2026-12-11 02:29:34` | `cowrie.session.params` |
| `2026-12-11 02:29:35` | `cowrie.command.input` |
| `2026-12-11 02:29:35` | `cowrie.command.input` |
| `2026-12-11 02:29:35` | `cowrie.command.input` |
| `2026-12-11 02:29:35` | `cowrie.command.input` |
| `2026-12-11 02:29:35` | `cowrie.command.input` |
| `2026-12-11 02:29:35` | `cowrie.command.input` |
| `2026-12-11 02:29:35` | `cowrie.command.input` |
| `2026-12-11 02:29:35` | `cowrie.command.input` |
| `2026-12-11 02:29:35` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `195.178.110[.]228` to AbuseIPDB if not already reported
- [ ] Block `195.178.110[.]228` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-7a2da14bcac3

| Field | Detail |
|---|---|
| **Source IP** | `176.53.159[.]196` |
| **First Seen** | 2026-12-11 02:30 |
| **Last Seen** | 2026-12-11 02:30 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-11 02:30:32` | `cowrie.session.connect` |
| `2026-12-11 02:30:32` | `cowrie.client.version` |
| `2026-12-11 02:30:33` | `cowrie.client.kex` |
| `2026-12-11 02:30:33` | `cowrie.login.success` |
| `2026-12-11 02:30:33` | `cowrie.direct-tcpip.request` |
| `2026-12-11 02:30:33` | `cowrie.direct-tcpip.data` |
| `2026-12-11 02:30:33` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `176.53.159[.]196` to AbuseIPDB if not already reported
- [ ] Block `176.53.159[.]196` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-0bfb42dea692

| Field | Detail |
|---|---|
| **Source IP** | `78.128.112[.]74` |
| **First Seen** | 2026-12-11 02:37 |
| **Last Seen** | 2026-12-11 02:37 |
| **Session Duration** | 2s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `echo 'SSH check'` |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-11 02:37:21` | `cowrie.session.connect` |
| `2026-12-11 02:37:21` | `cowrie.client.version` |
| `2026-12-11 02:37:21` | `cowrie.client.kex` |
| `2026-12-11 02:37:22` | `cowrie.login.success` |
| `2026-12-11 02:37:23` | `cowrie.session.params` |
| `2026-12-11 02:37:23` | `cowrie.command.input` |
| `2026-12-11 02:37:23` | `cowrie.log.closed` |
| `2026-12-11 02:37:24` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `78.128.112[.]74` to AbuseIPDB if not already reported
- [ ] Block `78.128.112[.]74` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-2952e34d96dc

| Field | Detail |
|---|---|
| **Source IP** | `80.94.95[.]118` |
| **First Seen** | 2026-12-11 02:42 |
| **Last Seen** | 2026-12-11 02:42 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-11 02:42:48` | `cowrie.session.connect` |
| `2026-12-11 02:42:48` | `cowrie.client.version` |
| `2026-12-11 02:42:48` | `cowrie.client.kex` |
| `2026-12-11 02:42:48` | `cowrie.login.success` |
| `2026-12-11 02:42:48` | `cowrie.direct-tcpip.request` |
| `2026-12-11 02:42:48` | `cowrie.direct-tcpip.ja4` |
| `2026-12-11 02:42:48` | `cowrie.direct-tcpip.data` |
| `2026-12-11 02:42:49` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `80.94.95[.]118` to AbuseIPDB if not already reported
- [ ] Block `80.94.95[.]118` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-eee5318387ab

| Field | Detail |
|---|---|
| **Source IP** | `77.90.185[.]29` |
| **First Seen** | 2026-12-11 02:42 |
| **Last Seen** | 2026-12-11 02:42 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-11 02:42:59` | `cowrie.session.connect` |
| `2026-12-11 02:42:59` | `cowrie.client.version` |
| `2026-12-11 02:42:59` | `cowrie.client.kex` |
| `2026-12-11 02:42:59` | `cowrie.login.success` |
| `2026-12-11 02:42:59` | `cowrie.direct-tcpip.request` |
| `2026-12-11 02:42:59` | `cowrie.direct-tcpip.ja4` |
| `2026-12-11 02:42:59` | `cowrie.direct-tcpip.data` |
| `2026-12-11 02:42:59` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `77.90.185[.]29` to AbuseIPDB if not already reported
- [ ] Block `77.90.185[.]29` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-5bb1f7351018

| Field | Detail |
|---|---|
| **Source IP** | `114.98.230[.]202` |
| **First Seen** | 2026-12-11 03:13 |
| **Last Seen** | 2026-12-11 03:18 |
| **Session Duration** | 300s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `cat /proc/version 2>/dev/null, for f in /sys/class/dmi/id/sys_vendor /sys/class/dmi/id/product_name /sys/class/dmi/id/bios_vendor /sys/class/dmi/id/board_vendor; do printf '%s=' "$f"; cat "$f" 2>/dev/null | head -c 64; echo; done; printf 'hypervisor_flag='; grep -m1 -o hypervisor /proc/cpuinfo 2>/dev/null; echo; printf 'block='; ls /sys/block 2>/dev/null | tr '\n' ',' | head -c 200; echo; printf 'detectvirt='; (systemd-detect-virt 2>/dev/null || echo '-'); echo; printf 'dockerenv='; ([ -f /.dockerenv ] && echo yes || echo no); echo; prin, systemd-detect-virt 2 > /dev/null, echo -, [ -f /.dockerenv ]` |
| **TTPs (MITRE)** | T1078 · T1083 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-11 03:13:55` | `cowrie.session.connect` |
| `2026-12-11 03:13:55` | `cowrie.client.version` |
| `2026-12-11 03:13:55` | `cowrie.client.kex` |
| `2026-12-11 03:13:56` | `cowrie.login.success` |
| `2026-12-11 03:13:58` | `cowrie.session.params` |
| `2026-12-11 03:13:58` | `cowrie.command.input` |
| `2026-12-11 03:13:59` | `cowrie.session.params` |
| `2026-12-11 03:13:59` | `cowrie.command.input` |
| `2026-12-11 03:13:59` | `cowrie.command.input` |
| `2026-12-11 03:13:59` | `cowrie.command.failed` |
| `2026-12-11 03:13:59` | `cowrie.command.input` |
| `2026-12-11 03:13:59` | `cowrie.command.input` |
| `2026-12-11 03:13:59` | `cowrie.command.input` |
| `2026-12-11 03:13:59` | `cowrie.command.input` |
| `2026-12-11 03:13:59` | `cowrie.command.input` |
| … | _27 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `114.98.230[.]202` to AbuseIPDB if not already reported
- [ ] Block `114.98.230[.]202` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-bf28fe30d785

| Field | Detail |
|---|---|
| **Source IP** | `118.47.116[.]87` |
| **First Seen** | 2026-12-11 03:19 |
| **Last Seen** | 2026-12-11 03:19 |
| **Session Duration** | 4s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-11 03:19:27` | `cowrie.session.connect` |
| `2026-12-11 03:19:27` | `cowrie.client.version` |
| `2026-12-11 03:19:27` | `cowrie.client.kex` |
| `2026-12-11 03:19:30` | `cowrie.login.success` |
| `2026-12-11 03:19:30` | `cowrie.direct-tcpip.request` |
| `2026-12-11 03:19:31` | `cowrie.direct-tcpip.ja4` |
| `2026-12-11 03:19:31` | `cowrie.direct-tcpip.data` |
| `2026-12-11 03:19:31` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `118.47.116[.]87` to AbuseIPDB if not already reported
- [ ] Block `118.47.116[.]87` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-814b3187a110

| Field | Detail |
|---|---|
| **Source IP** | `45.89.63[.]172` |
| **First Seen** | 2026-12-11 03:29 |
| **Last Seen** | 2026-12-11 03:29 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-11 03:29:38` | `cowrie.session.connect` |
| `2026-12-11 03:29:38` | `cowrie.client.version` |
| `2026-12-11 03:29:38` | `cowrie.client.kex` |
| `2026-12-11 03:29:39` | `cowrie.login.success` |
| `2026-12-11 03:29:39` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `45.89.63[.]172` to AbuseIPDB if not already reported
- [ ] Block `45.89.63[.]172` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-8a0c716b73cf

| Field | Detail |
|---|---|
| **Source IP** | `118.145.246[.]44` |
| **First Seen** | 2026-12-11 03:31 |
| **Last Seen** | 2026-12-11 03:31 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-11 03:31:34` | `cowrie.session.connect` |
| `2026-12-11 03:31:34` | `cowrie.client.version` |
| `2026-12-11 03:31:35` | `cowrie.client.kex` |
| `2026-12-11 03:31:35` | `cowrie.login.success` |
| `2026-12-11 03:31:36` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `118.145.246[.]44` to AbuseIPDB if not already reported
- [ ] Block `118.145.246[.]44` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-0eaf785f776d

| Field | Detail |
|---|---|
| **Source IP** | `114.98.230[.]202` |
| **First Seen** | 2026-12-11 03:31 |
| **Last Seen** | 2026-12-11 03:31 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-11 03:31:39` | `cowrie.session.connect` |
| `2026-12-11 03:31:39` | `cowrie.client.version` |
| `2026-12-11 03:31:39` | `cowrie.client.kex` |
| `2026-12-11 03:31:40` | `cowrie.login.success` |
| `2026-12-11 03:31:40` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `114.98.230[.]202` to AbuseIPDB if not already reported
- [ ] Block `114.98.230[.]202` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-40f1f536a26a

| Field | Detail |
|---|---|
| **Source IP** | `222.97.112[.]179` |
| **First Seen** | 2026-12-11 03:37 |
| **Last Seen** | 2026-12-11 03:38 |
| **Session Duration** | 34s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `lghkel, zpz}ld, zalee, za, &k`g&k|zpkfq)ES[M` |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-11 03:37:52` | `cowrie.session.connect` |
| `2026-12-11 03:37:53` | `cowrie.login.success` |
| `2026-12-11 03:37:53` | `cowrie.session.params` |
| `2026-12-11 03:37:54` | `cowrie.command.input` |
| `2026-12-11 03:37:54` | `cowrie.command.failed` |
| `2026-12-11 03:37:54` | `cowrie.command.input` |
| `2026-12-11 03:37:54` | `cowrie.command.failed` |
| `2026-12-11 03:37:55` | `cowrie.command.input` |
| `2026-12-11 03:37:55` | `cowrie.command.failed` |
| `2026-12-11 03:37:55` | `cowrie.command.input` |
| `2026-12-11 03:37:55` | `cowrie.command.failed` |
| `2026-12-11 03:37:56` | `cowrie.command.input` |
| `2026-12-11 03:37:56` | `cowrie.command.input` |
| `2026-12-11 03:37:56` | `cowrie.command.failed` |
| `2026-12-11 03:37:56` | `cowrie.command.failed` |
| … | _2 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `222.97.112[.]179` to AbuseIPDB if not already reported
- [ ] Block `222.97.112[.]179` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-1f1a86ae7608

| Field | Detail |
|---|---|
| **Source IP** | `222.97.112[.]179` |
| **First Seen** | 2026-12-11 03:39 |
| **Last Seen** | 2026-12-11 03:39 |
| **Session Duration** | 34s |
| **Login Attempts** | 2 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `zalee, za, &k`g&k|zpkfq)ES[M, g & k | zpkfq` |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-11 03:39:02` | `cowrie.session.connect` |
| `2026-12-11 03:39:03` | `cowrie.login.success` |
| `2026-12-11 03:39:04` | `cowrie.login.success` |
| `2026-12-11 03:39:05` | `cowrie.session.params` |
| `2026-12-11 03:39:06` | `cowrie.command.input` |
| `2026-12-11 03:39:06` | `cowrie.command.failed` |
| `2026-12-11 03:39:06` | `cowrie.command.input` |
| `2026-12-11 03:39:06` | `cowrie.command.failed` |
| `2026-12-11 03:39:06` | `cowrie.command.input` |
| `2026-12-11 03:39:06` | `cowrie.command.input` |
| `2026-12-11 03:39:06` | `cowrie.command.failed` |
| `2026-12-11 03:39:06` | `cowrie.command.failed` |
| `2026-12-11 03:39:37` | `cowrie.log.closed` |
| `2026-12-11 03:39:37` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `222.97.112[.]179` to AbuseIPDB if not already reported
- [ ] Block `222.97.112[.]179` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-e1a4e771dbc4

| Field | Detail |
|---|---|
| **Source IP** | `35.210.208[.]22` |
| **First Seen** | 2026-12-11 03:52 |
| **Last Seen** | 2026-12-11 03:52 |
| **Session Duration** | 2s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-11 03:52:55` | `cowrie.session.connect` |
| `2026-12-11 03:52:55` | `cowrie.client.version` |
| `2026-12-11 03:52:55` | `cowrie.client.kex` |
| `2026-12-11 03:52:57` | `cowrie.login.success` |
| `2026-12-11 03:52:57` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `35.210.208[.]22` to AbuseIPDB if not already reported
- [ ] Block `35.210.208[.]22` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-d50be3f3fedb

| Field | Detail |
|---|---|
| **Source IP** | `35.210.145[.]127` |
| **First Seen** | 2026-12-11 03:56 |
| **Last Seen** | 2026-12-11 03:56 |
| **Session Duration** | 2s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-11 03:56:34` | `cowrie.session.connect` |
| `2026-12-11 03:56:34` | `cowrie.client.version` |
| `2026-12-11 03:56:34` | `cowrie.client.kex` |
| `2026-12-11 03:56:37` | `cowrie.login.success` |
| `2026-12-11 03:56:37` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `35.210.145[.]127` to AbuseIPDB if not already reported
- [ ] Block `35.210.145[.]127` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-1d8d8f71650b

| Field | Detail |
|---|---|
| **Source IP** | `120.26.83[.]180` |
| **First Seen** | 2026-12-11 04:00 |
| **Last Seen** | 2026-12-11 04:00 |
| **Session Duration** | 2s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `uname -s -m` |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-11 04:00:55` | `cowrie.session.connect` |
| `2026-12-11 04:00:55` | `cowrie.client.version` |
| `2026-12-11 04:00:55` | `cowrie.client.kex` |
| `2026-12-11 04:00:56` | `cowrie.login.success` |
| `2026-12-11 04:00:57` | `cowrie.session.params` |
| `2026-12-11 04:00:57` | `cowrie.command.input` |
| `2026-12-11 04:00:57` | `cowrie.log.closed` |
| `2026-12-11 04:00:57` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `120.26.83[.]180` to AbuseIPDB if not already reported
- [ ] Block `120.26.83[.]180` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-d57d90365a71

| Field | Detail |
|---|---|
| **Source IP** | `193.47.62[.]152` |
| **First Seen** | 2026-12-11 04:01 |
| **Last Seen** | 2026-12-11 04:01 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `/bin/./uname -s -v -n -r -m` |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-11 04:01:51` | `cowrie.session.connect` |
| `2026-12-11 04:01:51` | `cowrie.client.version` |
| `2026-12-11 04:01:51` | `cowrie.client.kex` |
| `2026-12-11 04:01:51` | `cowrie.login.success` |
| `2026-12-11 04:01:52` | `cowrie.session.params` |
| `2026-12-11 04:01:52` | `cowrie.command.input` |
| `2026-12-11 04:01:52` | `cowrie.log.closed` |
| `2026-12-11 04:01:52` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `193.47.62[.]152` to AbuseIPDB if not already reported
- [ ] Block `193.47.62[.]152` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-603331f1b957

| Field | Detail |
|---|---|
| **Source IP** | `50.6.197[.]187` |
| **First Seen** | 2026-12-11 04:02 |
| **Last Seen** | 2026-12-11 04:02 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-11 04:02:16` | `cowrie.session.connect` |
| `2026-12-11 04:02:16` | `cowrie.client.version` |
| `2026-12-11 04:02:16` | `cowrie.client.kex` |
| `2026-12-11 04:02:16` | `cowrie.login.success` |
| `2026-12-11 04:02:16` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `50.6.197[.]187` to AbuseIPDB if not already reported
- [ ] Block `50.6.197[.]187` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-46740383ae1c

| Field | Detail |
|---|---|
| **Source IP** | `101.91.114[.]194` |
| **First Seen** | 2026-12-11 04:05 |
| **Last Seen** | 2026-12-11 04:10 |
| **Session Duration** | 302s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1105 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-11 04:05:43` | `cowrie.session.connect` |
| `2026-12-11 04:05:44` | `cowrie.client.version` |
| `2026-12-11 04:05:44` | `cowrie.client.kex` |
| `2026-12-11 04:05:45` | `cowrie.login.success` |
| `2026-12-11 04:10:45` | `cowrie.session.file_upload` |
| `2026-12-11 04:10:45` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `101.91.114[.]194` to AbuseIPDB if not already reported
- [ ] Block `101.91.114[.]194` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-f8e234d6a02a

| Field | Detail |
|---|---|
| **Source IP** | `77.90.185[.]29` |
| **First Seen** | 2026-12-11 04:45 |
| **Last Seen** | 2026-12-11 04:45 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-11 04:45:08` | `cowrie.session.connect` |
| `2026-12-11 04:45:08` | `cowrie.client.version` |
| `2026-12-11 04:45:08` | `cowrie.client.kex` |
| `2026-12-11 04:45:08` | `cowrie.login.success` |
| `2026-12-11 04:45:09` | `cowrie.direct-tcpip.request` |
| `2026-12-11 04:45:09` | `cowrie.direct-tcpip.ja4` |
| `2026-12-11 04:45:09` | `cowrie.direct-tcpip.data` |
| `2026-12-11 04:45:09` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `77.90.185[.]29` to AbuseIPDB if not already reported
- [ ] Block `77.90.185[.]29` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-b19d807bc6c5

| Field | Detail |
|---|---|
| **Source IP** | `138.226.239[.]233` |
| **First Seen** | 2026-12-11 04:45 |
| **Last Seen** | 2026-12-11 04:45 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-11 04:45:31` | `cowrie.session.connect` |
| `2026-12-11 04:45:31` | `cowrie.client.version` |
| `2026-12-11 04:45:32` | `cowrie.client.kex` |
| `2026-12-11 04:45:32` | `cowrie.login.success` |
| `2026-12-11 04:45:32` | `cowrie.direct-tcpip.request` |
| `2026-12-11 04:45:32` | `cowrie.direct-tcpip.ja4` |
| `2026-12-11 04:45:32` | `cowrie.direct-tcpip.data` |
| `2026-12-11 04:45:32` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `138.226.239[.]233` to AbuseIPDB if not already reported
- [ ] Block `138.226.239[.]233` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-747139d803fd

| Field | Detail |
|---|---|
| **Source IP** | `35.210.160[.]81` |
| **First Seen** | 2026-12-11 04:51 |
| **Last Seen** | 2026-12-11 04:51 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `Accept: application/json, Connection: close` |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-11 04:51:14` | `cowrie.session.connect` |
| `2026-12-11 04:51:14` | `cowrie.login.success` |
| `2026-12-11 04:51:14` | `cowrie.session.params` |
| `2026-12-11 04:51:14` | `cowrie.command.input` |
| `2026-12-11 04:51:14` | `cowrie.command.failed` |
| `2026-12-11 04:51:14` | `cowrie.command.input` |
| `2026-12-11 04:51:14` | `cowrie.command.failed` |
| `2026-12-11 04:51:14` | `cowrie.command.input` |
| `2026-12-11 04:51:14` | `cowrie.log.closed` |
| `2026-12-11 04:51:14` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `35.210.160[.]81` to AbuseIPDB if not already reported
- [ ] Block `35.210.160[.]81` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### Additional priority cases (5) — compact view

| Case | Severity | Source IP | First Seen | Auth | Cmds | DL | TTPs |
|---|---|---|---|---|---|---|---|
| IR-32aed6bd4c8b | HIGH | `35.210.160[.]81` | 2026-12-11 04:51 | Y | 1 | 0 | `T1078` |
| IR-e89fe965082b | HIGH | `35.210.160[.]81` | 2026-12-11 04:51 | Y | 2 | 0 | `T1078` |
| IR-87d4934f7243 | HIGH | `35.210.160[.]81` | 2026-12-11 04:51 | Y | 0 | 0 | `T1078` |
| IR-a0f85639e71d | HIGH | `35.210.160[.]81` | 2026-12-11 04:51 | Y | 13 | 0 | `T1078` |
| IR-15a2e1a8f9bf | MEDIUM | `195.178.110[.]228` | 2026-12-11 02:24 | N | 7 | 0 | `` |

---

## 📡 Reconnaissance Activity — Grouped by Source IP

> Repeated connect/close sessions with no auth success, commands, or downloads.
> Grouped within a 120-minute window per IP to reduce noise.

| IP | Sessions | First Seen | Last Seen | Duration | Login Attempts | TTPs | Severity |
|---|---|---|---|---|---|---|---|
| `104.238.118[.]239` | 1 | 2026-12-11 03:06 | 2026-12-11 03:08 | 120s | 0 | `T1592` | 🟢 LOW |
| `114.98.230[.]202` | 1 | 2026-12-11 03:06 | 2026-12-11 03:08 | 120s | 0 | `T1592` | 🟢 LOW |
| `120.26.83[.]180` | 1 | 2026-12-11 04:00 | 2026-12-11 04:00 | 0s | 0 | `T1592` | 🟢 LOW |
| `18.218.118[.]203` | 1 | 2026-12-11 04:16 | 2026-12-11 04:16 | 0s | 0 | `T1592` | 🟢 LOW |
| `209.97.160[.]11` | 1 | 2026-12-11 02:32 | 2026-12-11 02:32 | 0s | 0 | `T1592` | 🟢 LOW |
| `3.130.168[.]2` | 1 | 2026-12-11 03:14 | 2026-12-11 03:14 | 0s | 0 | `T1592` | 🟢 LOW |
| `35.210.145[.]127` | 1 | 2026-12-11 03:56 | 2026-12-11 03:56 | 3s | 0 | `T1592` | 🟢 LOW |
| `35.210.160[.]81` | 1 | 2026-12-11 04:51 | 2026-12-11 04:51 | 0s | 0 | `T1592` | 🟢 LOW |
| `35.210.208[.]22` | 1 | 2026-12-11 03:52 | 2026-12-11 03:52 | 2s | 0 | `T1592` | 🟢 LOW |
| `35.210.250[.]26` | 1 | 2026-12-11 04:07 | 2026-12-11 04:07 | 0s | 0 | `T1592` | 🟢 LOW |
| `35.210.94[.]212` | 1 | 2026-12-11 04:05 | 2026-12-11 04:05 | 0s | 0 | `T1592` | 🟢 LOW |
| `50.6.197[.]187` | 1 | 2026-12-11 04:02 | 2026-12-11 04:02 | 0s | 0 | `T1592` | 🟢 LOW |
| `64.62.197[.]137` | 1 | 2026-12-11 03:55 | 2026-12-11 03:55 | 2s | 0 | `T1592` | 🟢 LOW |
| `64.62.197[.]75` | 1 | 2026-12-11 02:39 | 2026-12-11 02:39 | 4s | 0 | `T1592` | 🟢 LOW |
| `66.132.159[.]154` | 1 | 2026-12-11 03:53 | 2026-12-11 03:53 | 15s | 0 | `T1592` | 🟢 LOW |
| `66.132.172[.]187` | 1 | 2026-12-11 04:33 | 2026-12-11 04:33 | 15s | 0 | `T1592` | 🟢 LOW |
| `66.132.186[.]198` | 1 | 2026-12-11 04:32 | 2026-12-11 04:32 | 15s | 0 | `T1592` | 🟢 LOW |
| `66.132.186[.]202` | 1 | 2026-12-11 03:53 | 2026-12-11 03:53 | 15s | 0 | `T1592` | 🟢 LOW |
| `66.132.195[.]72` | 1 | 2026-12-11 04:34 | 2026-12-11 04:34 | 15s | 0 | `T1592` | 🟢 LOW |
| `66.132.195[.]77` | 1 | 2026-12-11 03:52 | 2026-12-11 03:52 | 15s | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]130` | 1 | 2026-12-11 03:11 | 2026-12-11 03:11 | 0s | 0 | `T1592` | 🟢 LOW |
| `78.128.112[.]74` | 1 | 2026-12-11 02:37 | 2026-12-11 02:37 | 6s | 0 | `T1592` | 🟢 LOW |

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
| `3.130.168[.]2` | US | Amazon Technologies Inc. | **100** ⚠️ | 50 |
| `78.128.112[.]74` | BG | Lir.bg EOOD | **100** ⚠️ | 0 |
| `195.178.110[.]228` | NL | TECHOFF SRV LIMITED | **100** ⚠️ | 50 |
| `18.218.118[.]203` | US | Amazon Technologies Inc. | **100** ⚠️ | 50 |
| `77.90.185[.]29` | LT | Limited Network LTD | **100** ⚠️ | 0 |
| `104.238.118[.]239` | US | GoDaddy.com, LLC | **100** ⚠️ | 45 |
| `35.210.208[.]22` | BE | Google LLC | **100** ⚠️ | 50 |
| `222.97.112[.]179` | KR | Korea Telecom | **100** ⚠️ | 50 |
| `101.91.114[.]194` | CN | CHINANET SHANGHAI PROVINCE NETWORK | **100** ⚠️ | 50 |
| `35.210.160[.]81` | BE | Google LLC | **100** ⚠️ | 50 |

---

## 🎯 Top TTPs Observed (MITRE ATT&CK)

| TTP ID | Count |
|---|---|
| [T1592](https://attack.mitre.org/techniques/T1592) | 31 |
| [T1078](https://attack.mitre.org/techniques/T1078) | 30 |
| [T1059.004](https://attack.mitre.org/techniques/T1059/004) | 4 |
| [T1083](https://attack.mitre.org/techniques/T1083) | 1 |
| [T1105](https://attack.mitre.org/techniques/T1105) | 1 |

---

## 🔕 False Positive Summary (9 filtered)

| Reason | Count |
|---|---|
| AbuseIPDB score 0 below threshold 25 | 3 |
| AbuseIPDB score 5 below threshold 25 | 1 |
| Mass-scanner pattern: no commands, no downloads, ≤2 login attempts | 5 |

> FP threshold: AbuseIPDB score < 25. Known scanner ISPs auto-filtered.

---

## ⚙️ Pipeline Health

| Tool | Role | Status |
|---|---|---|
| Tool 05  | Network Monitor (port 2222) | ✅ HEALTHY |
| Tool 26  | Incident Timeline Generator | ✅ 61 cases |
| Tool 34  | Credential Extractor        | ✅ 121 attempts |
| Tool 35  | SSH Fingerprint Aggregator  | ✅ 14 fingerprints |
| Tool 36  | Command Clustering          | ✅ 15 clusters |
| Tool 27  | Threat Intel Feeder         | ✅ 41 IPs enriched |
| Tool 29  | False Positive Tracker      | ✅ 9 filtered (14.8%) |
| Tool 30  | Metric Exporter             | ✅ stats.json written |
| Tool 30b | ASN Clustering              | ✅ 18 ASNs |
| Tool 31  | Malware Analyzer            | ✅ 49 files |
| Tool 33  | YARA Classifier             | ✅ 39 classified |
| Tool 28  | SOC Handover Report         | ✅ This report (v2.2) |

> **Report grouping:** 30 priority case(s) shown individually · 22 recon entry/entries in table (0 group(s) consolidating 0 session(s)).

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
_Report time: 2026-12-11T04:57:49Z_
