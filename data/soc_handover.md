# 🛡 THIR · SOC Shift Handover Report

| Field | Value |
|---|---|
| **Report Date** | 2026-12-19 |
| **Generated At** | 2026-12-19T02:58:29Z |
| **Shift Time** | 02:58 UTC |
| **Honeypot Status** | ✅ HEALTHY |
| **Source** | Cowrie SSH Honeypot · Oracle Cloud HA · Port 2222 |

---

## 📊 Executive Summary

| Metric | Value |
|---|---|
| Total Sessions Captured | **48** |
| Confirmed Threats | **39** |
| False Positives Filtered | **9** (18.8%) |
| Unique Attacker IPs | **34** |
| Countries of Origin | **17** |
| High Severity Cases | **20** |
| Medium Severity Cases | **0** |
| Low Severity Cases | **28** |
| Malware Samples Analyzed | **9** HIGH · **26** MED · 0 empty upload attempt(s) |

---

## 🔑 Credential Intelligence

| Metric | Value |
|---|---|
| Total Auth Attempts | **64** |
| Unique Credential Pairs | **57** |
| Unique Usernames | **25** |
| Unique Passwords | **44** |
| Successful Auth Pairs | **60** |

**Top Usernames:**

| Username | Attempts |
|---|---|
| `root` | 13 |
| `oracle` | 9 |
| `mysql` | 6 |
| `hadoop` | 4 |
| `admin` | 4 |

**Top Passwords:**

| Password | Attempts |
|---|---|
| `admin` | 5 |
| `Host: 129.80.119.236:23` | 4 |
| `12345678` | 3 |
| `123456` | 3 |
| `root` | 3 |

**Top Credential Pairs:**

| Username | Password | Attempts |
|---|---|---|
| `test` | `test` | 2 |
| `admin` | `admin` | 2 |
| `admin` | `Admin@1234` | 2 |
| `master` | `master` | 2 |
| `root` | `root` | 2 |

**⚠️ Successful Auth Pairs (Priority — cross-reference with IR cases):**

| Username | Password | Source IP | Timestamp |
|---|---|---|---|
| `root` | `ubuntu` | `121.229.204.80` | 2026-12-19T00:13:17 |
| `oracle` | `oracle123` | `93.123.109.181` | 2026-12-19T00:39:28 |
| `hadoop` | `hadoop` | `93.123.109.181` | 2026-12-19T00:43:14 |
| `hadoop` | `12345678` | `93.123.109.181` | 2026-12-19T00:49:38 |
| `hadoop` | `123456` | `93.123.109.181` | 2026-12-19T00:52:49 |
| `hadoop` | `1234567890` | `93.123.109.181` | 2026-12-19T00:56:02 |
| `test` | `test` | `10.0.0.73` | 2026-12-19T01:01:17 |
| `oracle` | `oracle1234a` | `93.123.109.181` | 2026-12-19T01:02:24 |
| `admin` | `admin` | `77.90.185.29` | 2026-12-19T01:02:25 |
| `test` | `test` | `77.90.185.29` | 2026-12-19T01:04:45 |
| `backups` | `123456` | `80.94.95.118` | 2026-12-19T01:05:13 |
| `oracle` | `qwer1234` | `93.123.109.181` | 2026-12-19T01:05:42 |
| `admin` | `Admin@1234` | `77.90.185.29` | 2026-12-19T01:06:32 |
| `admin` | `Admin@1234` | `10.0.0.73` | 2026-12-19T01:06:45 |
| `oracle` | `1q2w3e4r` | `93.123.109.181` | 2026-12-19T01:09:00 |
| `oracle` | `q1w2e3r4` | `93.123.109.181` | 2026-12-19T01:12:09 |
| `root` | `admin!@#123` | `115.190.211.2` | 2026-12-19T01:14:46 |
| `oracle` | `1qaz@WSX3edc` | `93.123.109.181` | 2026-12-19T01:15:19 |
| `oracle` | `1qaz@WSX` | `93.123.109.181` | 2026-12-19T01:18:30 |
| `oracle` | `p@ssw0rd` | `93.123.109.181` | 2026-12-19T01:21:37 |
_… 40 more successful pair(s) in credentials.json_

---

## 🖥 SSH Fingerprint Intelligence

| Metric | Value |
|---|---|
| Total Sessions Parsed | **48** |
| Sessions with Fingerprint | **11** |
| Unique HASSH Fingerprints | **11** |

**Client Family Distribution:**

| Client Family | Sessions |
|---|---|
| Go SSH scanner | 13 |
| OpenSSH | 2 |
| libssh | 2 |
| Paramiko (Python) | 1 |
| Unknown | 1 |

**⚠️ Botnet/Scanner KEX Signatures Detected:**

| HASSH | Signature | Sessions | IPs |
|---|---|---|---|
| `16443846184e...` | Generic scanner | 7 | 2 |
| `7d01d047ace6...` | Mirai/variant | 2 | 2 |
| `f02b0c462905...` | libssh-based | 2 | 2 |
| `98f63c4d9c87...` | Generic scanner | 1 | 1 |
| `98ddc5604ef6...` | Modern SSH client | 1 | 1 |

**Top Fingerprints:**

| HASSH | Client | Sessions | IPs | Botnet Sig |
|---|---|---|---|---|
| `16443846184e...` | Go SSH scanner | 7 | 2 | Generic scanner |
| `7d01d047ace6...` | Go SSH scanner | 2 | 2 | Mirai/variant |
| `f02b0c462905...` | OpenSSH | 2 | 2 | libssh-based |
| `98f63c4d9c87...` | Go SSH scanner | 1 | 1 | Generic scanner |
| `98ddc5604ef6...` | Go SSH scanner | 1 | 1 | Modern SSH client |
| `084386fa7ae5...` | Go SSH scanner | 1 | 1 | Mirai/variant |
| `0079dec6da0c...` | libssh | 1 | 1 | Mirai/variant |
| `a2de0f306611...` | Paramiko (Python) | 1 | 1 | Mirai/variant |

---

## 🌐 ASN Cluster Intelligence

| Metric | Value |
|---|---|
| Total IPs Analysed | **34** |
| Unique ASNs | **19** |
| High-Risk ASNs | **14** |
| Anon Infrastructure ASNs | **0** |

**Top Attack ASNs:**

| ASN | Provider | IPs | Risk |
|---|---|---|---|
| `AS0` |  | 9 | HIGH |
| `AS25369` | Hydra Communications Ltd | 4 | LOW |
| `AS15169` | Google LLC | 3 | HIGH |
| `AS396982` | Google LLC | 2 | LOW |
| `AS4134` | CHINANET BACKBONE | 2 | HIGH |
| `AS36947` | Telecom Algeria | 1 | LOW |
| `AS137718` | Beijing Volcano Engine Technology Co., Ltd. | 1 | HIGH |
| `AS6181` | Cincinnati Bell Telephone Company LLC | 1 | HIGH |

---

---

## 🚨 Priority Cases — Immediate Attention (20)

> Cases with auth success, command execution, or file downloads.
> Each requires individual review. Never grouped.

### 🔴 HIGH · IR-6537d66e1e31

| Field | Detail |
|---|---|
| **Source IP** | `121.229.204[.]80` |
| **First Seen** | 2026-12-19 00:13 |
| **Last Seen** | 2026-12-19 00:14 |
| **Session Duration** | 91s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1105 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-19 00:13:15` | `cowrie.session.connect` |
| `2026-12-19 00:13:15` | `cowrie.client.version` |
| `2026-12-19 00:13:16` | `cowrie.client.kex` |
| `2026-12-19 00:13:17` | `cowrie.login.success` |
| `2026-12-19 00:14:46` | `cowrie.session.file_upload` |
| `2026-12-19 00:14:47` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `121.229.204[.]80` to AbuseIPDB if not already reported
- [ ] Block `121.229.204[.]80` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-1d03cc63914a

| Field | Detail |
|---|---|
| **Source IP** | `93.123.109[.]181` |
| **First Seen** | 2026-12-19 00:39 |
| **Last Seen** | 2026-12-19 00:39 |
| **Session Duration** | 2s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `/bin/./uname -s -v -n -r -m` |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-19 00:39:27` | `cowrie.session.connect` |
| `2026-12-19 00:39:27` | `cowrie.client.version` |
| `2026-12-19 00:39:27` | `cowrie.client.kex` |
| `2026-12-19 00:39:28` | `cowrie.login.success` |
| `2026-12-19 00:39:29` | `cowrie.session.params` |
| `2026-12-19 00:39:29` | `cowrie.command.input` |
| `2026-12-19 00:39:29` | `cowrie.log.closed` |
| `2026-12-19 00:39:29` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `93.123.109[.]181` to AbuseIPDB if not already reported
- [ ] Block `93.123.109[.]181` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-ed76c5f54d9f

| Field | Detail |
|---|---|
| **Source IP** | `77.90.185[.]29` |
| **First Seen** | 2026-12-19 01:02 |
| **Last Seen** | 2026-12-19 01:02 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-19 01:02:25` | `cowrie.session.connect` |
| `2026-12-19 01:02:25` | `cowrie.client.version` |
| `2026-12-19 01:02:25` | `cowrie.client.kex` |
| `2026-12-19 01:02:25` | `cowrie.login.success` |
| `2026-12-19 01:02:25` | `cowrie.direct-tcpip.request` |
| `2026-12-19 01:02:25` | `cowrie.direct-tcpip.ja4` |
| `2026-12-19 01:02:25` | `cowrie.direct-tcpip.data` |
| `2026-12-19 01:02:25` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `77.90.185[.]29` to AbuseIPDB if not already reported
- [ ] Block `77.90.185[.]29` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-a6ff660db525

| Field | Detail |
|---|---|
| **Source IP** | `80.94.95[.]118` |
| **First Seen** | 2026-12-19 01:05 |
| **Last Seen** | 2026-12-19 01:05 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-19 01:05:13` | `cowrie.session.connect` |
| `2026-12-19 01:05:13` | `cowrie.client.version` |
| `2026-12-19 01:05:13` | `cowrie.client.kex` |
| `2026-12-19 01:05:13` | `cowrie.login.success` |
| `2026-12-19 01:05:14` | `cowrie.direct-tcpip.request` |
| `2026-12-19 01:05:14` | `cowrie.direct-tcpip.ja4` |
| `2026-12-19 01:05:14` | `cowrie.direct-tcpip.data` |
| `2026-12-19 01:05:14` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `80.94.95[.]118` to AbuseIPDB if not already reported
- [ ] Block `80.94.95[.]118` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-2d0904f73ba9

| Field | Detail |
|---|---|
| **Source IP** | `115.190.211[.]2` |
| **First Seen** | 2026-12-19 01:14 |
| **Last Seen** | 2026-12-19 01:14 |
| **Session Duration** | 8s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `free -m | grep Mem | awk '{print $2, $3, $4}', for f in /sys/class/dmi/id/sys_vendor /sys/class/dmi/id/product_name /sys/class/dmi/id/bios_vendor /sys/class/dmi/id/board_vendor; do printf '%s=' "$f"; cat "$f" 2>/dev/null | head -c 64; echo; done; printf 'hypervisor_flag='; grep -m1 -o hypervisor /proc/cpuinfo 2>/dev/null; echo; printf 'block='; ls /sys/block 2>/dev/null | tr '\n' ',' | head -c 200; echo; printf 'detectvirt='; (systemd-detect-virt 2>/dev/null || echo '-'); echo; printf 'dockerenv='; ([ -f /.dockerenv ] && echo yes || echo no); echo; prin, systemd-detect-virt 2 > /dev/null, echo -, [ -f /.dockerenv ]` |
| **TTPs (MITRE)** | T1078 · T1083 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-19 01:14:45` | `cowrie.session.connect` |
| `2026-12-19 01:14:45` | `cowrie.client.version` |
| `2026-12-19 01:14:46` | `cowrie.client.kex` |
| `2026-12-19 01:14:46` | `cowrie.login.success` |
| `2026-12-19 01:14:48` | `cowrie.session.params` |
| `2026-12-19 01:14:48` | `cowrie.command.input` |
| `2026-12-19 01:14:48` | `cowrie.session.params` |
| `2026-12-19 01:14:48` | `cowrie.command.input` |
| `2026-12-19 01:14:48` | `cowrie.command.input` |
| `2026-12-19 01:14:48` | `cowrie.command.failed` |
| `2026-12-19 01:14:48` | `cowrie.command.input` |
| `2026-12-19 01:14:48` | `cowrie.command.input` |
| `2026-12-19 01:14:48` | `cowrie.command.input` |
| `2026-12-19 01:14:48` | `cowrie.command.input` |
| `2026-12-19 01:14:48` | `cowrie.command.input` |
| … | _34 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `115.190.211[.]2` to AbuseIPDB if not already reported
- [ ] Block `115.190.211[.]2` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-4efddaaecf06

| Field | Detail |
|---|---|
| **Source IP** | `115.190.211[.]2` |
| **First Seen** | 2026-12-19 01:22 |
| **Last Seen** | 2026-12-19 01:22 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-19 01:22:29` | `cowrie.session.connect` |
| `2026-12-19 01:22:29` | `cowrie.client.version` |
| `2026-12-19 01:22:29` | `cowrie.client.kex` |
| `2026-12-19 01:22:32` | `cowrie.login.success` |
| `2026-12-19 01:22:32` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `115.190.211[.]2` to AbuseIPDB if not already reported
- [ ] Block `115.190.211[.]2` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-c78f4be8b2aa

| Field | Detail |
|---|---|
| **Source IP** | `122.53.61[.]90` |
| **First Seen** | 2026-12-19 01:32 |
| **Last Seen** | 2026-12-19 01:32 |
| **Session Duration** | 16s |
| **Login Attempts** | 2 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `/ip cloud print, ifconfig, uname -a, cat /proc/cpuinfo, ps | grep '[Mm]iner'` |
| **TTPs (MITRE)** | T1057 · T1078 · T1083 · T1110.001 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-19 01:32:17` | `cowrie.session.connect` |
| `2026-12-19 01:32:17` | `cowrie.client.version` |
| `2026-12-19 01:32:17` | `cowrie.client.kex` |
| `2026-12-19 01:32:20` | `cowrie.login.failed` |
| `2026-12-19 01:32:21` | `cowrie.login.success` |
| `2026-12-19 01:32:22` | `cowrie.session.params` |
| `2026-12-19 01:32:22` | `cowrie.command.input` |
| `2026-12-19 01:32:22` | `cowrie.command.failed` |
| `2026-12-19 01:32:22` | `cowrie.log.closed` |
| `2026-12-19 01:32:23` | `cowrie.session.params` |
| `2026-12-19 01:32:23` | `cowrie.command.input` |
| `2026-12-19 01:32:24` | `cowrie.log.closed` |
| `2026-12-19 01:32:25` | `cowrie.session.params` |
| `2026-12-19 01:32:25` | `cowrie.command.input` |
| `2026-12-19 01:32:25` | `cowrie.log.closed` |
| … | _19 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `122.53.61[.]90` to AbuseIPDB if not already reported
- [ ] Block `122.53.61[.]90` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-2e782a8b8489

| Field | Detail |
|---|---|
| **Source IP** | `43.156.39[.]60` |
| **First Seen** | 2026-12-19 01:32 |
| **Last Seen** | 2026-12-19 01:32 |
| **Session Duration** | 4s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-19 01:32:21` | `cowrie.session.connect` |
| `2026-12-19 01:32:21` | `cowrie.client.version` |
| `2026-12-19 01:32:21` | `cowrie.client.kex` |
| `2026-12-19 01:32:23` | `cowrie.login.success` |
| `2026-12-19 01:32:25` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `43.156.39[.]60` to AbuseIPDB if not already reported
- [ ] Block `43.156.39[.]60` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-de7daabf7ade

| Field | Detail |
|---|---|
| **Source IP** | `216.68.128[.]121` |
| **First Seen** | 2026-12-19 01:47 |
| **Last Seen** | 2026-12-19 01:48 |
| **Session Duration** | 79s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `echo __SSHB_0__; cat /proc/loadavg; ec=$?; echo; echo __SSHE_0_${ec}__; echo __SSHB_1__; uptime; ec=$?; echo; echo __SSHE_1_${ec}__; echo __SSHB_2__; cat /proc/uptime; ec=$?; echo; echo __SSHE_2_${ec}__; echo __SSHB_3__; uname -a; ec=$?; echo; echo __SSHE_3_${ec}__; echo __SSHB_4__; uname -r; ec=$?; echo; echo __SSHE_4_${ec}__; echo __SSHB_5__; cat /proc/version; ec=$?; echo; echo __SSHE_5_${ec}__; echo __SSHB_6__; cat /proc/sys/kernel/osrelease; ec=$?; echo; echo __SSHE_6_${ec}__; echo __SSHB_7__; hostname` |
| **TTPs (MITRE)** | T1003.008 · T1078 · T1083 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-19 01:47:16` | `cowrie.session.connect` |
| `2026-12-19 01:47:16` | `cowrie.client.version` |
| `2026-12-19 01:47:16` | `cowrie.client.kex` |
| `2026-12-19 01:47:25` | `cowrie.login.success` |
| `2026-12-19 01:47:34` | `cowrie.session.params` |
| `2026-12-19 01:47:34` | `cowrie.command.input` |
| `2026-12-19 01:47:39` | `cowrie.log.closed` |
| `2026-12-19 01:48:35` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `216.68.128[.]121` to AbuseIPDB if not already reported
- [ ] Block `216.68.128[.]121` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-f9b848bb9b6c

| Field | Detail |
|---|---|
| **Source IP** | `45.198.224[.]192` |
| **First Seen** | 2026-12-19 01:53 |
| **Last Seen** | 2026-12-19 01:53 |
| **Session Duration** | 4s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `echo QZ9$((3+4)), (3+4` |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-19 01:53:41` | `cowrie.session.connect` |
| `2026-12-19 01:53:41` | `cowrie.login.success` |
| `2026-12-19 01:53:42` | `cowrie.session.params` |
| `2026-12-19 01:53:42` | `cowrie.command.input` |
| `2026-12-19 01:53:42` | `cowrie.command.input` |
| `2026-12-19 01:53:46` | `cowrie.log.closed` |
| `2026-12-19 01:53:46` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `45.198.224[.]192` to AbuseIPDB if not already reported
- [ ] Block `45.198.224[.]192` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-7040535e24bc

| Field | Detail |
|---|---|
| **Source IP** | `93.123.109[.]181` |
| **First Seen** | 2026-12-19 02:05 |
| **Last Seen** | 2026-12-19 02:05 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `/bin/./uname -s -v -n -r -m` |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-19 02:05:19` | `cowrie.session.connect` |
| `2026-12-19 02:05:19` | `cowrie.client.version` |
| `2026-12-19 02:05:19` | `cowrie.client.kex` |
| `2026-12-19 02:05:20` | `cowrie.login.success` |
| `2026-12-19 02:05:20` | `cowrie.session.params` |
| `2026-12-19 02:05:20` | `cowrie.command.input` |
| `2026-12-19 02:05:21` | `cowrie.log.closed` |
| `2026-12-19 02:05:21` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `93.123.109[.]181` to AbuseIPDB if not already reported
- [ ] Block `93.123.109[.]181` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-fa29a50ff177

| Field | Detail |
|---|---|
| **Source IP** | `35.210.226[.]150` |
| **First Seen** | 2026-12-19 02:21 |
| **Last Seen** | 2026-12-19 02:21 |
| **Session Duration** | 2s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-19 02:21:05` | `cowrie.session.connect` |
| `2026-12-19 02:21:05` | `cowrie.client.version` |
| `2026-12-19 02:21:05` | `cowrie.client.kex` |
| `2026-12-19 02:21:07` | `cowrie.login.success` |
| `2026-12-19 02:21:07` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `35.210.226[.]150` to AbuseIPDB if not already reported
- [ ] Block `35.210.226[.]150` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-0fdf67c96d48

| Field | Detail |
|---|---|
| **Source IP** | `35.210.42[.]29` |
| **First Seen** | 2026-12-19 02:47 |
| **Last Seen** | 2026-12-19 02:47 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `Accept: application/json, Connection: close` |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-19 02:47:15` | `cowrie.session.connect` |
| `2026-12-19 02:47:15` | `cowrie.login.success` |
| `2026-12-19 02:47:16` | `cowrie.session.params` |
| `2026-12-19 02:47:16` | `cowrie.command.input` |
| `2026-12-19 02:47:16` | `cowrie.command.failed` |
| `2026-12-19 02:47:16` | `cowrie.command.input` |
| `2026-12-19 02:47:16` | `cowrie.command.failed` |
| `2026-12-19 02:47:16` | `cowrie.command.input` |
| `2026-12-19 02:47:16` | `cowrie.log.closed` |
| `2026-12-19 02:47:16` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `35.210.42[.]29` to AbuseIPDB if not already reported
- [ ] Block `35.210.42[.]29` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-fbd3586d8c6e

| Field | Detail |
|---|---|
| **Source IP** | `35.210.42[.]29` |
| **First Seen** | 2026-12-19 02:47 |
| **Last Seen** | 2026-12-19 02:47 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `HL:19` |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-19 02:47:16` | `cowrie.session.connect` |
| `2026-12-19 02:47:16` | `cowrie.login.success` |
| `2026-12-19 02:47:17` | `cowrie.session.params` |
| `2026-12-19 02:47:17` | `cowrie.command.input` |
| `2026-12-19 02:47:17` | `cowrie.command.failed` |
| `2026-12-19 02:47:17` | `cowrie.command.input` |
| `2026-12-19 02:47:18` | `cowrie.log.closed` |
| `2026-12-19 02:47:18` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `35.210.42[.]29` to AbuseIPDB if not already reported
- [ ] Block `35.210.42[.]29` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-215e26680aae

| Field | Detail |
|---|---|
| **Source IP** | `35.210.42[.]29` |
| **First Seen** | 2026-12-19 02:47 |
| **Last Seen** | 2026-12-19 02:47 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `User-Agent: nerva/1.0, Accept-Encoding: gzip` |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-19 02:47:17` | `cowrie.session.connect` |
| `2026-12-19 02:47:17` | `cowrie.login.success` |
| `2026-12-19 02:47:17` | `cowrie.session.params` |
| `2026-12-19 02:47:17` | `cowrie.command.input` |
| `2026-12-19 02:47:17` | `cowrie.command.failed` |
| `2026-12-19 02:47:17` | `cowrie.command.input` |
| `2026-12-19 02:47:17` | `cowrie.command.failed` |
| `2026-12-19 02:47:17` | `cowrie.command.input` |
| `2026-12-19 02:47:18` | `cowrie.log.closed` |
| `2026-12-19 02:47:18` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `35.210.42[.]29` to AbuseIPDB if not already reported
- [ ] Block `35.210.42[.]29` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-fb28411501b2

| Field | Detail |
|---|---|
| **Source IP** | `35.210.42[.]29` |
| **First Seen** | 2026-12-19 02:47 |
| **Last Seen** | 2026-12-19 02:47 |
| **Session Duration** | 5s |
| **Login Attempts** | 2 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-19 02:47:18` | `cowrie.session.connect` |
| `2026-12-19 02:47:18` | `cowrie.login.success` |
| `2026-12-19 02:47:18` | `cowrie.login.success` |
| `2026-12-19 02:47:18` | `cowrie.session.params` |
| `2026-12-19 02:47:23` | `cowrie.log.closed` |
| `2026-12-19 02:47:23` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `35.210.42[.]29` to AbuseIPDB if not already reported
- [ ] Block `35.210.42[.]29` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-ce413924e0e2

| Field | Detail |
|---|---|
| **Source IP** | `35.210.42[.]29` |
| **First Seen** | 2026-12-19 02:47 |
| **Last Seen** | 2026-12-19 02:47 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `User-Agent: nerva/1.0, Content-Length: 399, Content-Type: text/xml; charset=utf-8, Soapaction: , Accept-Encoding: gzip` |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-19 02:47:23` | `cowrie.session.connect` |
| `2026-12-19 02:47:23` | `cowrie.login.success` |
| `2026-12-19 02:47:24` | `cowrie.session.params` |
| `2026-12-19 02:47:24` | `cowrie.command.input` |
| `2026-12-19 02:47:24` | `cowrie.command.failed` |
| `2026-12-19 02:47:24` | `cowrie.command.input` |
| `2026-12-19 02:47:24` | `cowrie.command.failed` |
| `2026-12-19 02:47:24` | `cowrie.command.input` |
| `2026-12-19 02:47:24` | `cowrie.command.failed` |
| `2026-12-19 02:47:24` | `cowrie.command.input` |
| `2026-12-19 02:47:24` | `cowrie.command.failed` |
| `2026-12-19 02:47:24` | `cowrie.command.input` |
| `2026-12-19 02:47:24` | `cowrie.command.failed` |
| `2026-12-19 02:47:24` | `cowrie.command.input` |
| `2026-12-19 02:47:24` | `cowrie.command.input` |
| … | _12 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `35.210.42[.]29` to AbuseIPDB if not already reported
- [ ] Block `35.210.42[.]29` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-babb0d0a3764

| Field | Detail |
|---|---|
| **Source IP** | `35.210.42[.]29` |
| **First Seen** | 2026-12-19 02:47 |
| **Last Seen** | 2026-12-19 02:47 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/127.0.0[.]0 Safari/537.36` |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-19 02:47:24` | `cowrie.session.connect` |
| `2026-12-19 02:47:24` | `cowrie.login.success` |
| `2026-12-19 02:47:24` | `cowrie.session.params` |
| `2026-12-19 02:47:24` | `cowrie.command.input` |
| `2026-12-19 02:47:24` | `cowrie.command.input` |
| `2026-12-19 02:47:24` | `cowrie.log.closed` |
| `2026-12-19 02:47:24` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `35.210.42[.]29` to AbuseIPDB if not already reported
- [ ] Block `35.210.42[.]29` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-6d28184a3e09

| Field | Detail |
|---|---|
| **Source IP** | `93.123.109[.]181` |
| **First Seen** | 2026-12-19 02:50 |
| **Last Seen** | 2026-12-19 02:50 |
| **Session Duration** | 5s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-19 02:50:31` | `cowrie.session.connect` |
| `2026-12-19 02:50:31` | `cowrie.client.version` |
| `2026-12-19 02:50:31` | `cowrie.client.kex` |
| `2026-12-19 02:50:32` | `cowrie.login.success` |
| `2026-12-19 02:50:36` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `93.123.109[.]181` to AbuseIPDB if not already reported
- [ ] Block `93.123.109[.]181` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-e514fedd3bdc

| Field | Detail |
|---|---|
| **Source IP** | `62.60.203[.]191` |
| **First Seen** | 2026-12-19 02:51 |
| **Last Seen** | 2026-12-19 02:51 |
| **Session Duration** | 12s |
| **Login Attempts** | 2 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `/ip cloud print, ifconfig, uname -a, cat /proc/cpuinfo, ps | grep '[Mm]iner'` |
| **TTPs (MITRE)** | T1057 · T1078 · T1083 · T1110.001 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-19 02:51:03` | `cowrie.session.connect` |
| `2026-12-19 02:51:03` | `cowrie.client.version` |
| `2026-12-19 02:51:04` | `cowrie.client.kex` |
| `2026-12-19 02:51:04` | `cowrie.login.failed` |
| `2026-12-19 02:51:06` | `cowrie.login.success` |
| `2026-12-19 02:51:07` | `cowrie.session.params` |
| `2026-12-19 02:51:07` | `cowrie.command.input` |
| `2026-12-19 02:51:07` | `cowrie.command.failed` |
| `2026-12-19 02:51:07` | `cowrie.log.closed` |
| `2026-12-19 02:51:08` | `cowrie.session.params` |
| `2026-12-19 02:51:08` | `cowrie.command.input` |
| `2026-12-19 02:51:08` | `cowrie.log.closed` |
| `2026-12-19 02:51:09` | `cowrie.session.params` |
| `2026-12-19 02:51:09` | `cowrie.command.input` |
| `2026-12-19 02:51:09` | `cowrie.log.closed` |
| … | _19 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `62.60.203[.]191` to AbuseIPDB if not already reported
- [ ] Block `62.60.203[.]191` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

---

## 📡 Reconnaissance Activity — Grouped by Source IP

> Repeated connect/close sessions with no auth success, commands, or downloads.
> Grouped within a 120-minute window per IP to reduce noise.

| IP | Sessions | First Seen | Last Seen | Duration | Login Attempts | TTPs | Severity |
|---|---|---|---|---|---|---|---|
| `104.238.118[.]239` | **2** | 2026-12-19 00:50 | 2026-12-19 02:34 | 2m | 0 | `T1592` | 🟢 LOW |
| `93.123.109[.]181` | **2** | 2026-12-19 00:46 | 2026-12-19 02:02 | 0m | 0 | `T1592` | 🟢 LOW |
| `111.173.158[.]252` | 1 | 2026-12-19 02:17 | 2026-12-19 02:17 | 12s | 0 | `T1592` | 🟢 LOW |
| `121.224.5[.]228` | 1 | 2026-12-19 00:06 | 2026-12-19 00:08 | 120s | 0 | `T1592` | 🟢 LOW |
| `151.243.11[.]192` | 1 | 2026-12-19 02:37 | 2026-12-19 02:37 | 3s | 0 | `T1592` | 🟢 LOW |
| `186.195.16[.]41` | 1 | 2026-12-19 00:01 | 2026-12-19 00:03 | 102s | 0 | `T1592` | 🟢 LOW |
| `186.195.16[.]41` | 1 | 2026-12-19 02:13 | 2026-12-19 02:14 | 80s | 0 | `T1592` | 🟢 LOW |
| `200.86.58[.]50` | 1 | 2026-12-19 01:28 | 2026-12-19 01:28 | 0s | 0 | `T1592` | 🟢 LOW |
| `35.210.196[.]80` | 1 | 2026-12-19 02:25 | 2026-12-19 02:25 | 0s | 0 | `T1592` | 🟢 LOW |
| `35.210.226[.]150` | 1 | 2026-12-19 02:21 | 2026-12-19 02:21 | 3s | 0 | `T1592` | 🟢 LOW |
| `35.210.42[.]29` | 1 | 2026-12-19 02:47 | 2026-12-19 02:47 | 0s | 0 | `T1592` | 🟢 LOW |
| `35.94.216[.]139` | 1 | 2026-12-19 01:50 | 2026-12-19 01:50 | 0s | 0 | `T1592` | 🟢 LOW |
| `66.132.159[.]127` | 1 | 2026-12-19 02:43 | 2026-12-19 02:43 | 15s | 0 | `T1592` | 🟢 LOW |
| `70.32.86[.]195` | 1 | 2026-12-19 01:34 | 2026-12-19 01:35 | 73s | 0 | `T1592` | 🟢 LOW |
| `72.56.18[.]45` | 1 | 2026-12-19 02:53 | 2026-12-19 02:53 | 0s | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]120` | 1 | 2026-12-19 00:13 | 2026-12-19 00:13 | 0s | 0 | `T1592` | 🟢 LOW |
| `85.155.15[.]188` | 1 | 2026-12-19 00:16 | 2026-12-19 00:16 | 10s | 0 | `T1592` | 🟢 LOW |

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
| `70.32.86[.]195` | US | GoDaddy.com, LLC | **100** ⚠️ | 50 |
| `186.195.16[.]41` | BR | BRASIL TECPAR | AMIGO | AVATO | **100** ⚠️ | 19 |
| `122.53.61[.]90` | PH | SMEPNA2016110984894_RIVERA MEDICAL CENTER INC. | **100** ⚠️ | 2 |
| `111.173.158[.]252` | CN | CHINANET HUBEI PROVINCE NETWORK | **100** ⚠️ | 12 |
| `80.94.95[.]118` | RO | UNMANAGED LTD | **100** ⚠️ | 50 |
| `104.238.118[.]239` | US | GoDaddy.com, LLC | **100** ⚠️ | 45 |
| `216.68.128[.]121` | US | CINCINNATI BELL | **100** ⚠️ | 9 |
| `115.190.211[.]2` | CN | Beijing Volcano Engine Technology Co., Ltd. | **100** ⚠️ | 28 |
| `77.90.185[.]29` | GB | IIC RAIL LIMITED | **100** ⚠️ | 50 |
| `35.210.42[.]29` | BE | Google LLC | **100** ⚠️ | 50 |

---

## 🎯 Top TTPs Observed (MITRE ATT&CK)

| TTP ID | Count |
|---|---|
| [T1078](https://attack.mitre.org/techniques/T1078) | 20 |
| [T1592](https://attack.mitre.org/techniques/T1592) | 19 |
| [T1083](https://attack.mitre.org/techniques/T1083) | 4 |
| [T1057](https://attack.mitre.org/techniques/T1057) | 2 |
| [T1110.001](https://attack.mitre.org/techniques/T1110/001) | 2 |

---

## 🔕 False Positive Summary (9 filtered)

| Reason | Count |
|---|---|
| AbuseIPDB score 0 below threshold 25 | 6 |
| AbuseIPDB score 24 below threshold 25 | 1 |
| Mass-scanner pattern: no commands, no downloads, ≤2 login attempts | 2 |

> FP threshold: AbuseIPDB score < 25. Known scanner ISPs auto-filtered.

---

## ⚙️ Pipeline Health

| Tool | Role | Status |
|---|---|---|
| Tool 05  | Network Monitor (port 2222) | ✅ HEALTHY |
| Tool 26  | Incident Timeline Generator | ✅ 48 cases |
| Tool 34  | Credential Extractor        | ✅ 64 attempts |
| Tool 35  | SSH Fingerprint Aggregator  | ✅ 11 fingerprints |
| Tool 36  | Command Clustering          | ✅ 10 clusters |
| Tool 27  | Threat Intel Feeder         | ✅ 34 IPs enriched |
| Tool 29  | False Positive Tracker      | ✅ 9 filtered (18.8%) |
| Tool 30  | Metric Exporter             | ✅ stats.json written |
| Tool 30b | ASN Clustering              | ✅ 19 ASNs |
| Tool 31  | Malware Analyzer            | ✅ 49 files |
| Tool 33  | YARA Classifier             | ✅ 39 classified |
| Tool 28  | SOC Handover Report         | ✅ This report (v2.2) |

> **Report grouping:** 20 priority case(s) shown individually · 17 recon entry/entries in table (2 group(s) consolidating 4 session(s)).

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
_Report time: 2026-12-19T02:58:29Z_
