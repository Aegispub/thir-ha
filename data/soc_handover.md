# 🛡 THIR · SOC Shift Handover Report

| Field | Value |
|---|---|
| **Report Date** | 2026-12-26 |
| **Generated At** | 2026-12-26T03:43:42Z |
| **Shift Time** | 03:43 UTC |
| **Honeypot Status** | ✅ HEALTHY |
| **Source** | Cowrie SSH Honeypot · Oracle Cloud HA · Port 2222 |

---

## 📊 Executive Summary

| Metric | Value |
|---|---|
| Total Sessions Captured | **112** |
| Confirmed Threats | **99** |
| False Positives Filtered | **13** (11.6%) |
| Unique Attacker IPs | **68** |
| Countries of Origin | **26** |
| High Severity Cases | **70** |
| Medium Severity Cases | **0** |
| Low Severity Cases | **42** |
| Malware Samples Analyzed | **9** HIGH · **26** MED · 0 empty upload attempt(s) |

---

## 🔑 Credential Intelligence

| Metric | Value |
|---|---|
| Total Auth Attempts | **141** |
| Unique Credential Pairs | **118** |
| Unique Usernames | **42** |
| Unique Passwords | **94** |
| Successful Auth Pairs | **122** |

**Top Usernames:**

| Username | Attempts |
|---|---|
| `root` | 38 |
| `admin` | 25 |
| `developer` | 2 |
| `superv` | 2 |
| `spectrum` | 2 |

**Top Passwords:**

| Password | Attempts |
|---|---|
| `` | 12 |
| `123456` | 10 |
| `123` | 7 |
| `vivo12345` | 6 |
| `admin` | 4 |

**Top Credential Pairs:**

| Username | Password | Attempts |
|---|---|---|
| `admin` | `vivo12345` | 6 |
| `root` | `` | 6 |
| `admin` | `admin` | 4 |
| `admin` | `Admin@1234` | 4 |
| `root` | `123456` | 3 |

**⚠️ Successful Auth Pairs (Priority — cross-reference with IR cases):**

| Username | Password | Source IP | Timestamp |
|---|---|---|---|
| `admin` | `vivo12345` | `138.226.239.233` | 2026-12-26T00:01:24 |
| `root` | `1234567` | `2.57.122.209` | 2026-12-26T00:03:22 |
| `admin` | `vivo12345` | `138.226.239.234` | 2026-12-26T00:04:07 |
| `admin` | `admin` | `138.226.239.234` | 2026-12-26T00:05:28 |
| `root` | `12345678` | `2.57.122.209` | 2026-12-26T00:05:37 |
| `admin` | `vivo12345` | `10.0.0.73` | 2026-12-26T00:06:37 |
| `admin` | `Admin@1234` | `10.0.0.73` | 2026-12-26T00:07:04 |
| `root` | `123456789` | `2.57.122.209` | 2026-12-26T00:07:51 |
| `admin` | `Admin@1234` | `77.90.185.29` | 2026-12-26T00:08:18 |
| `developer` | `Developer@2025` | `103.214.55.11` | 2026-12-26T00:09:58 |
| `developer` | `PCUZd9AGS2hw` | `103.214.55.11` | 2026-12-26T00:10:00 |
| `root` | `1234567890` | `2.57.122.209` | 2026-12-26T00:10:07 |
| `superv` | `superv` | `10.0.0.73` | 2026-12-26T00:11:02 |
| `superv` | `sz4UNQBipFqz` | `10.0.0.73` | 2026-12-26T00:11:03 |
| `spectrum` | `spectrum123` | `10.0.0.73` | 2026-12-26T00:12:25 |
| `spectrum` | `XxKFq7bhqctZ` | `10.0.0.73` | 2026-12-26T00:12:27 |
| `root` | `123abc` | `2.57.122.209` | 2026-12-26T00:12:28 |
| `root` | `1q2w3e4r` | `2.57.122.209` | 2026-12-26T00:14:45 |
| `root` | `P@ssw0rd123` | `2.57.122.209` | 2026-12-26T00:17:04 |
| `scott` | `scott123` | `10.0.0.73` | 2026-12-26T00:17:07 |
_… 102 more successful pair(s) in credentials.json_

---

## 🖥 SSH Fingerprint Intelligence

| Metric | Value |
|---|---|
| Total Sessions Parsed | **112** |
| Sessions with Fingerprint | **19** |
| Unique HASSH Fingerprints | **19** |

**Client Family Distribution:**

| Client Family | Sessions |
|---|---|
| Go SSH scanner | 53 |
| OpenSSH | 22 |
| Unknown | 3 |
| libssh | 2 |
| Nmap scanner | 1 |

**⚠️ Botnet/Scanner KEX Signatures Detected:**

| HASSH | Signature | Sessions | IPs |
|---|---|---|---|
| `2ec37a7cc8da...` | Mirai/variant | 36 | 2 |
| `f02b0c462905...` | libssh-based | 20 | 20 |
| `7d01d047ace6...` | Mirai/variant | 6 | 3 |
| `f1e5e9d24e5e...` | Mirai/variant | 2 | 1 |
| `c80a4c0a662b...` | Generic scanner | 2 | 1 |

**Top Fingerprints:**

| HASSH | Client | Sessions | IPs | Botnet Sig |
|---|---|---|---|---|
| `2ec37a7cc8da...` | Go SSH scanner | 36 | 2 | Mirai/variant |
| `f02b0c462905...` | OpenSSH | 20 | 20 | libssh-based |
| `7d01d047ace6...` | Go SSH scanner | 6 | 3 | Mirai/variant |
| `f1e5e9d24e5e...` | Go SSH scanner | 2 | 1 | Mirai/variant |
| `95420f9d932d...` | Unknown | 2 | 2 | — |
| `c80a4c0a662b...` | Go SSH scanner | 2 | 1 | Generic scanner |
| `bc3aee897af7...` | OpenSSH | 1 | 1 | Mirai/variant |
| `16443846184e...` | Go SSH scanner | 1 | 1 | Generic scanner |

---

## ⚔️ Attack Campaign Intelligence

| Metric | Value |
|---|---|
| Total Command Clusters | **38** |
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
cat /proc/mounts; /bin/busybox PPKQI
```
Source IPs: `2.181.1.99`

---

## 🌐 ASN Cluster Intelligence

| Metric | Value |
|---|---|
| Total IPs Analysed | **68** |
| Unique ASNs | **32** |
| High-Risk ASNs | **25** |
| Anon Infrastructure ASNs | **0** |

**Top Attack ASNs:**

| ASN | Provider | IPs | Risk |
|---|---|---|---|
| `AS0` |  | 19 | HIGH |
| `AS45102` | Alibaba (US) Technology Co., Ltd. | 7 | HIGH |
| `AS25369` | Hydra Communications Ltd | 5 | LOW |
| `AS396982` | Google LLC | 3 | LOW |
| `AS15169` | Google LLC | 2 | HIGH |
| `AS45090` | Shenzhen Tencent Computer Systems Company Limited | 2 | HIGH |
| `AS132203` | Tencent Building, Kejizhongyi Avenue | 2 | HIGH |
| `AS403092` | HOSTRAM LLC | 2 | HIGH |

---

---

## 🚨 Priority Cases — Immediate Attention (69)

> Cases with auth success, command execution, or file downloads.
> Each requires individual review. Never grouped.

### 🔴 HIGH · IR-f8918a11212b

| Field | Detail |
|---|---|
| **Source IP** | `138.226.239[.]233` |
| **First Seen** | 2026-12-26 00:01 |
| **Last Seen** | 2026-12-26 00:01 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-26 00:01:23` | `cowrie.session.connect` |
| `2026-12-26 00:01:23` | `cowrie.client.version` |
| `2026-12-26 00:01:23` | `cowrie.client.kex` |
| `2026-12-26 00:01:24` | `cowrie.login.success` |
| `2026-12-26 00:01:24` | `cowrie.direct-tcpip.request` |
| `2026-12-26 00:01:24` | `cowrie.direct-tcpip.ja4` |
| `2026-12-26 00:01:24` | `cowrie.direct-tcpip.data` |
| `2026-12-26 00:01:24` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `138.226.239[.]233` to AbuseIPDB if not already reported
- [ ] Block `138.226.239[.]233` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-9e796090179e

| Field | Detail |
|---|---|
| **Source IP** | `2.57.122[.]209` |
| **First Seen** | 2026-12-26 00:03 |
| **Last Seen** | 2026-12-26 00:03 |
| **Session Duration** | 9s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_afd5a58e4b46eafc13ba5b77cd3797d1_small_control'"'"' '"'"'check_afd5a58e4b46eafc13ba5b77cd3797d1'"'"'', printf '\n%s|%s\n' 'check_afd5a58e4b46eafc13ba5b77cd3797d1_small_control' 'check_afd5a58e4b46eafc13ba5b77cd3797d1', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_afd5a58e4b46eafc13ba5b77cd3797d1_small_math'"'"' "$((149*761+6))"', (149*761+6, printf '\n%s|%s\n' 'check_afd5a58e4b46eafc13ba5b77cd3797d1_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-26 00:03:18` | `cowrie.session.connect` |
| `2026-12-26 00:03:19` | `cowrie.client.version` |
| `2026-12-26 00:03:19` | `cowrie.client.kex` |
| `2026-12-26 00:03:22` | `cowrie.login.success` |
| `2026-12-26 00:03:24` | `cowrie.client.size` |
| `2026-12-26 00:03:25` | `cowrie.session.params` |
| `2026-12-26 00:03:26` | `cowrie.command.input` |
| `2026-12-26 00:03:26` | `cowrie.command.input` |
| `2026-12-26 00:03:26` | `cowrie.command.input` |
| `2026-12-26 00:03:26` | `cowrie.command.input` |
| `2026-12-26 00:03:26` | `cowrie.command.input` |
| `2026-12-26 00:03:26` | `cowrie.command.input` |
| `2026-12-26 00:03:26` | `cowrie.command.input` |
| `2026-12-26 00:03:26` | `cowrie.command.input` |
| `2026-12-26 00:03:26` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `2.57.122[.]209` to AbuseIPDB if not already reported
- [ ] Block `2.57.122[.]209` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-770f80248453

| Field | Detail |
|---|---|
| **Source IP** | `138.226.239[.]234` |
| **First Seen** | 2026-12-26 00:04 |
| **Last Seen** | 2026-12-26 00:04 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-26 00:04:06` | `cowrie.session.connect` |
| `2026-12-26 00:04:06` | `cowrie.client.version` |
| `2026-12-26 00:04:07` | `cowrie.client.kex` |
| `2026-12-26 00:04:07` | `cowrie.login.success` |
| `2026-12-26 00:04:07` | `cowrie.direct-tcpip.request` |
| `2026-12-26 00:04:07` | `cowrie.direct-tcpip.ja4` |
| `2026-12-26 00:04:07` | `cowrie.direct-tcpip.data` |
| `2026-12-26 00:04:07` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `138.226.239[.]234` to AbuseIPDB if not already reported
- [ ] Block `138.226.239[.]234` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-d6988abe7346

| Field | Detail |
|---|---|
| **Source IP** | `2.57.122[.]209` |
| **First Seen** | 2026-12-26 00:05 |
| **Last Seen** | 2026-12-26 00:05 |
| **Session Duration** | 10s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_f9f9dbdfe18512d459a2c998d7383286_small_control'"'"' '"'"'check_f9f9dbdfe18512d459a2c998d7383286'"'"'', printf '\n%s|%s\n' 'check_f9f9dbdfe18512d459a2c998d7383286_small_control' 'check_f9f9dbdfe18512d459a2c998d7383286', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_f9f9dbdfe18512d459a2c998d7383286_small_math'"'"' "$((186*792+71))"', (186*792+71, printf '\n%s|%s\n' 'check_f9f9dbdfe18512d459a2c998d7383286_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-26 00:05:33` | `cowrie.session.connect` |
| `2026-12-26 00:05:33` | `cowrie.client.version` |
| `2026-12-26 00:05:33` | `cowrie.client.kex` |
| `2026-12-26 00:05:37` | `cowrie.login.success` |
| `2026-12-26 00:05:39` | `cowrie.client.size` |
| `2026-12-26 00:05:39` | `cowrie.session.params` |
| `2026-12-26 00:05:40` | `cowrie.command.input` |
| `2026-12-26 00:05:40` | `cowrie.command.input` |
| `2026-12-26 00:05:40` | `cowrie.command.input` |
| `2026-12-26 00:05:40` | `cowrie.command.input` |
| `2026-12-26 00:05:40` | `cowrie.command.input` |
| `2026-12-26 00:05:40` | `cowrie.command.input` |
| `2026-12-26 00:05:40` | `cowrie.command.input` |
| `2026-12-26 00:05:40` | `cowrie.command.input` |
| `2026-12-26 00:05:40` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `2.57.122[.]209` to AbuseIPDB if not already reported
- [ ] Block `2.57.122[.]209` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-c4d29767c395

| Field | Detail |
|---|---|
| **Source IP** | `2.57.122[.]209` |
| **First Seen** | 2026-12-26 00:07 |
| **Last Seen** | 2026-12-26 00:08 |
| **Session Duration** | 13s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_e426a97c10be15f9ae79c637cca9f308_small_control'"'"' '"'"'check_e426a97c10be15f9ae79c637cca9f308'"'"'', printf '\n%s|%s\n' 'check_e426a97c10be15f9ae79c637cca9f308_small_control' 'check_e426a97c10be15f9ae79c637cca9f308', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_e426a97c10be15f9ae79c637cca9f308_small_math'"'"' "$((581*776+13))"', (581*776+13, printf '\n%s|%s\n' 'check_e426a97c10be15f9ae79c637cca9f308_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-26 00:07:47` | `cowrie.session.connect` |
| `2026-12-26 00:07:48` | `cowrie.client.version` |
| `2026-12-26 00:07:48` | `cowrie.client.kex` |
| `2026-12-26 00:07:51` | `cowrie.login.success` |
| `2026-12-26 00:07:54` | `cowrie.client.size` |
| `2026-12-26 00:07:55` | `cowrie.session.params` |
| `2026-12-26 00:07:56` | `cowrie.command.input` |
| `2026-12-26 00:07:56` | `cowrie.command.input` |
| `2026-12-26 00:07:56` | `cowrie.command.input` |
| `2026-12-26 00:07:56` | `cowrie.command.input` |
| `2026-12-26 00:07:56` | `cowrie.command.input` |
| `2026-12-26 00:07:56` | `cowrie.command.input` |
| `2026-12-26 00:07:56` | `cowrie.command.input` |
| `2026-12-26 00:07:56` | `cowrie.command.input` |
| `2026-12-26 00:07:56` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `2.57.122[.]209` to AbuseIPDB if not already reported
- [ ] Block `2.57.122[.]209` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-5bf00142c98e

| Field | Detail |
|---|---|
| **Source IP** | `77.90.185[.]29` |
| **First Seen** | 2026-12-26 00:08 |
| **Last Seen** | 2026-12-26 00:08 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-26 00:08:18` | `cowrie.session.connect` |
| `2026-12-26 00:08:18` | `cowrie.client.version` |
| `2026-12-26 00:08:18` | `cowrie.client.kex` |
| `2026-12-26 00:08:18` | `cowrie.login.success` |
| `2026-12-26 00:08:18` | `cowrie.direct-tcpip.request` |
| `2026-12-26 00:08:18` | `cowrie.direct-tcpip.ja4` |
| `2026-12-26 00:08:18` | `cowrie.direct-tcpip.data` |
| `2026-12-26 00:08:18` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `77.90.185[.]29` to AbuseIPDB if not already reported
- [ ] Block `77.90.185[.]29` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-21e05f9631df

| Field | Detail |
|---|---|
| **Source IP** | `103.214.55[.]11` |
| **First Seen** | 2026-12-26 00:09 |
| **Last Seen** | 2026-12-26 00:10 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-26 00:09:56` | `cowrie.session.connect` |
| `2026-12-26 00:09:56` | `cowrie.client.version` |
| `2026-12-26 00:09:57` | `cowrie.client.kex` |
| `2026-12-26 00:09:58` | `cowrie.login.success` |
| `2026-12-26 00:10:00` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `103.214.55[.]11` to AbuseIPDB if not already reported
- [ ] Block `103.214.55[.]11` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-acfc92db2126

| Field | Detail |
|---|---|
| **Source IP** | `2.57.122[.]209` |
| **First Seen** | 2026-12-26 00:10 |
| **Last Seen** | 2026-12-26 00:10 |
| **Session Duration** | 12s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_998b1086d4d80728efc1cf9b29088ac3_small_control'"'"' '"'"'check_998b1086d4d80728efc1cf9b29088ac3'"'"'', printf '\n%s|%s\n' 'check_998b1086d4d80728efc1cf9b29088ac3_small_control' 'check_998b1086d4d80728efc1cf9b29088ac3', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_998b1086d4d80728efc1cf9b29088ac3_small_math'"'"' "$((425*267+23))"', (425*267+23, printf '\n%s|%s\n' 'check_998b1086d4d80728efc1cf9b29088ac3_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-26 00:10:06` | `cowrie.session.connect` |
| `2026-12-26 00:10:06` | `cowrie.client.version` |
| `2026-12-26 00:10:06` | `cowrie.client.kex` |
| `2026-12-26 00:10:07` | `cowrie.login.success` |
| `2026-12-26 00:10:09` | `cowrie.client.size` |
| `2026-12-26 00:10:10` | `cowrie.session.params` |
| `2026-12-26 00:10:11` | `cowrie.command.input` |
| `2026-12-26 00:10:11` | `cowrie.command.input` |
| `2026-12-26 00:10:11` | `cowrie.command.input` |
| `2026-12-26 00:10:11` | `cowrie.command.input` |
| `2026-12-26 00:10:11` | `cowrie.command.input` |
| `2026-12-26 00:10:11` | `cowrie.command.input` |
| `2026-12-26 00:10:11` | `cowrie.command.input` |
| `2026-12-26 00:10:11` | `cowrie.command.input` |
| `2026-12-26 00:10:11` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `2.57.122[.]209` to AbuseIPDB if not already reported
- [ ] Block `2.57.122[.]209` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-b3391f5f1bf2

| Field | Detail |
|---|---|
| **Source IP** | `2.57.122[.]209` |
| **First Seen** | 2026-12-26 00:12 |
| **Last Seen** | 2026-12-26 00:12 |
| **Session Duration** | 12s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_979ee0eefb3f2c74aa8c8ae425a7218e_small_control'"'"' '"'"'check_979ee0eefb3f2c74aa8c8ae425a7218e'"'"'', printf '\n%s|%s\n' 'check_979ee0eefb3f2c74aa8c8ae425a7218e_small_control' 'check_979ee0eefb3f2c74aa8c8ae425a7218e', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_979ee0eefb3f2c74aa8c8ae425a7218e_small_math'"'"' "$((929*105+15))"', (929*105+15, printf '\n%s|%s\n' 'check_979ee0eefb3f2c74aa8c8ae425a7218e_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-26 00:12:20` | `cowrie.session.connect` |
| `2026-12-26 00:12:22` | `cowrie.client.version` |
| `2026-12-26 00:12:22` | `cowrie.client.kex` |
| `2026-12-26 00:12:28` | `cowrie.login.success` |
| `2026-12-26 00:12:29` | `cowrie.client.size` |
| `2026-12-26 00:12:30` | `cowrie.session.params` |
| `2026-12-26 00:12:30` | `cowrie.command.input` |
| `2026-12-26 00:12:30` | `cowrie.command.input` |
| `2026-12-26 00:12:30` | `cowrie.command.input` |
| `2026-12-26 00:12:30` | `cowrie.command.input` |
| `2026-12-26 00:12:30` | `cowrie.command.input` |
| `2026-12-26 00:12:30` | `cowrie.command.input` |
| `2026-12-26 00:12:30` | `cowrie.command.input` |
| `2026-12-26 00:12:30` | `cowrie.command.input` |
| `2026-12-26 00:12:30` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `2.57.122[.]209` to AbuseIPDB if not already reported
- [ ] Block `2.57.122[.]209` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-90cf08f8a364

| Field | Detail |
|---|---|
| **Source IP** | `2.57.122[.]209` |
| **First Seen** | 2026-12-26 00:14 |
| **Last Seen** | 2026-12-26 00:14 |
| **Session Duration** | 12s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_46770cb9d7001a5a5d3d7b0b9d670ac8_small_control'"'"' '"'"'check_46770cb9d7001a5a5d3d7b0b9d670ac8'"'"'', printf '\n%s|%s\n' 'check_46770cb9d7001a5a5d3d7b0b9d670ac8_small_control' 'check_46770cb9d7001a5a5d3d7b0b9d670ac8', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_46770cb9d7001a5a5d3d7b0b9d670ac8_small_math'"'"' "$((94*285+95))"', (94*285+95, printf '\n%s|%s\n' 'check_46770cb9d7001a5a5d3d7b0b9d670ac8_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-26 00:14:41` | `cowrie.session.connect` |
| `2026-12-26 00:14:42` | `cowrie.client.version` |
| `2026-12-26 00:14:42` | `cowrie.client.kex` |
| `2026-12-26 00:14:45` | `cowrie.login.success` |
| `2026-12-26 00:14:48` | `cowrie.client.size` |
| `2026-12-26 00:14:49` | `cowrie.session.params` |
| `2026-12-26 00:14:50` | `cowrie.command.input` |
| `2026-12-26 00:14:50` | `cowrie.command.input` |
| `2026-12-26 00:14:50` | `cowrie.command.input` |
| `2026-12-26 00:14:50` | `cowrie.command.input` |
| `2026-12-26 00:14:50` | `cowrie.command.input` |
| `2026-12-26 00:14:50` | `cowrie.command.input` |
| `2026-12-26 00:14:50` | `cowrie.command.input` |
| `2026-12-26 00:14:50` | `cowrie.command.input` |
| `2026-12-26 00:14:50` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `2.57.122[.]209` to AbuseIPDB if not already reported
- [ ] Block `2.57.122[.]209` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-af0aae8e293c

| Field | Detail |
|---|---|
| **Source IP** | `2.57.122[.]209` |
| **First Seen** | 2026-12-26 00:16 |
| **Last Seen** | 2026-12-26 00:17 |
| **Session Duration** | 14s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_9f81cad778fdc023743000a3117c1bb9_small_control'"'"' '"'"'check_9f81cad778fdc023743000a3117c1bb9'"'"'', printf '\n%s|%s\n' 'check_9f81cad778fdc023743000a3117c1bb9_small_control' 'check_9f81cad778fdc023743000a3117c1bb9', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_9f81cad778fdc023743000a3117c1bb9_small_math'"'"' "$((954*396+94))"', (954*396+94, printf '\n%s|%s\n' 'check_9f81cad778fdc023743000a3117c1bb9_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-26 00:16:59` | `cowrie.session.connect` |
| `2026-12-26 00:16:59` | `cowrie.client.version` |
| `2026-12-26 00:16:59` | `cowrie.client.kex` |
| `2026-12-26 00:17:04` | `cowrie.login.success` |
| `2026-12-26 00:17:06` | `cowrie.client.size` |
| `2026-12-26 00:17:07` | `cowrie.session.params` |
| `2026-12-26 00:17:08` | `cowrie.command.input` |
| `2026-12-26 00:17:08` | `cowrie.command.input` |
| `2026-12-26 00:17:08` | `cowrie.command.input` |
| `2026-12-26 00:17:08` | `cowrie.command.input` |
| `2026-12-26 00:17:08` | `cowrie.command.input` |
| `2026-12-26 00:17:08` | `cowrie.command.input` |
| `2026-12-26 00:17:08` | `cowrie.command.input` |
| `2026-12-26 00:17:08` | `cowrie.command.input` |
| `2026-12-26 00:17:08` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `2.57.122[.]209` to AbuseIPDB if not already reported
- [ ] Block `2.57.122[.]209` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-e84c74eba3f1

| Field | Detail |
|---|---|
| **Source IP** | `2.57.122[.]209` |
| **First Seen** | 2026-12-26 00:19 |
| **Last Seen** | 2026-12-26 00:19 |
| **Session Duration** | 11s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_1cdafed2b780852ffb344ff2fea57c49_small_control'"'"' '"'"'check_1cdafed2b780852ffb344ff2fea57c49'"'"'', printf '\n%s|%s\n' 'check_1cdafed2b780852ffb344ff2fea57c49_small_control' 'check_1cdafed2b780852ffb344ff2fea57c49', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_1cdafed2b780852ffb344ff2fea57c49_small_math'"'"' "$((408*820+15))"', (408*820+15, printf '\n%s|%s\n' 'check_1cdafed2b780852ffb344ff2fea57c49_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-26 00:19:18` | `cowrie.session.connect` |
| `2026-12-26 00:19:19` | `cowrie.client.version` |
| `2026-12-26 00:19:19` | `cowrie.client.kex` |
| `2026-12-26 00:19:22` | `cowrie.login.success` |
| `2026-12-26 00:19:24` | `cowrie.client.size` |
| `2026-12-26 00:19:25` | `cowrie.session.params` |
| `2026-12-26 00:19:26` | `cowrie.command.input` |
| `2026-12-26 00:19:26` | `cowrie.command.input` |
| `2026-12-26 00:19:26` | `cowrie.command.input` |
| `2026-12-26 00:19:26` | `cowrie.command.input` |
| `2026-12-26 00:19:26` | `cowrie.command.input` |
| `2026-12-26 00:19:26` | `cowrie.command.input` |
| `2026-12-26 00:19:26` | `cowrie.command.input` |
| `2026-12-26 00:19:26` | `cowrie.command.input` |
| `2026-12-26 00:19:26` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `2.57.122[.]209` to AbuseIPDB if not already reported
- [ ] Block `2.57.122[.]209` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-a85ca7e442ab

| Field | Detail |
|---|---|
| **Source IP** | `124.223.178[.]210` |
| **First Seen** | 2026-12-26 00:19 |
| **Last Seen** | 2026-12-26 00:19 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-26 00:19:50` | `cowrie.session.connect` |
| `2026-12-26 00:19:50` | `cowrie.client.version` |
| `2026-12-26 00:19:50` | `cowrie.client.kex` |
| `2026-12-26 00:19:51` | `cowrie.login.success` |
| `2026-12-26 00:19:53` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `124.223.178[.]210` to AbuseIPDB if not already reported
- [ ] Block `124.223.178[.]210` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-6ee12b940438

| Field | Detail |
|---|---|
| **Source IP** | `2.57.122[.]209` |
| **First Seen** | 2026-12-26 00:21 |
| **Last Seen** | 2026-12-26 00:21 |
| **Session Duration** | 10s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_85170b5f69a44dcec2b1c3b906e18f73_small_control'"'"' '"'"'check_85170b5f69a44dcec2b1c3b906e18f73'"'"'', printf '\n%s|%s\n' 'check_85170b5f69a44dcec2b1c3b906e18f73_small_control' 'check_85170b5f69a44dcec2b1c3b906e18f73', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_85170b5f69a44dcec2b1c3b906e18f73_small_math'"'"' "$((174*930+25))"', (174*930+25, printf '\n%s|%s\n' 'check_85170b5f69a44dcec2b1c3b906e18f73_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-26 00:21:29` | `cowrie.session.connect` |
| `2026-12-26 00:21:30` | `cowrie.client.version` |
| `2026-12-26 00:21:30` | `cowrie.client.kex` |
| `2026-12-26 00:21:33` | `cowrie.login.success` |
| `2026-12-26 00:21:36` | `cowrie.client.size` |
| `2026-12-26 00:21:36` | `cowrie.session.params` |
| `2026-12-26 00:21:37` | `cowrie.command.input` |
| `2026-12-26 00:21:37` | `cowrie.command.input` |
| `2026-12-26 00:21:37` | `cowrie.command.input` |
| `2026-12-26 00:21:37` | `cowrie.command.input` |
| `2026-12-26 00:21:37` | `cowrie.command.input` |
| `2026-12-26 00:21:37` | `cowrie.command.input` |
| `2026-12-26 00:21:37` | `cowrie.command.input` |
| `2026-12-26 00:21:37` | `cowrie.command.input` |
| `2026-12-26 00:21:37` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `2.57.122[.]209` to AbuseIPDB if not already reported
- [ ] Block `2.57.122[.]209` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-8eac8855f2b1

| Field | Detail |
|---|---|
| **Source IP** | `47.236.246[.]183` |
| **First Seen** | 2026-12-26 00:22 |
| **Last Seen** | 2026-12-26 00:22 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-26 00:22:05` | `cowrie.session.connect` |
| `2026-12-26 00:22:05` | `cowrie.client.version` |
| `2026-12-26 00:22:05` | `cowrie.client.kex` |
| `2026-12-26 00:22:06` | `cowrie.login.success` |
| `2026-12-26 00:22:08` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `47.236.246[.]183` to AbuseIPDB if not already reported
- [ ] Block `47.236.246[.]183` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-feb4d28c6eab

| Field | Detail |
|---|---|
| **Source IP** | `2.57.122[.]209` |
| **First Seen** | 2026-12-26 00:23 |
| **Last Seen** | 2026-12-26 00:23 |
| **Session Duration** | 12s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_4a3c9adb98567d677d07fee5246a5c69_small_control'"'"' '"'"'check_4a3c9adb98567d677d07fee5246a5c69'"'"'', printf '\n%s|%s\n' 'check_4a3c9adb98567d677d07fee5246a5c69_small_control' 'check_4a3c9adb98567d677d07fee5246a5c69', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_4a3c9adb98567d677d07fee5246a5c69_small_math'"'"' "$((62*4+90))"', (62*4+90, printf '\n%s|%s\n' 'check_4a3c9adb98567d677d07fee5246a5c69_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-26 00:23:39` | `cowrie.session.connect` |
| `2026-12-26 00:23:40` | `cowrie.client.version` |
| `2026-12-26 00:23:40` | `cowrie.client.kex` |
| `2026-12-26 00:23:44` | `cowrie.login.success` |
| `2026-12-26 00:23:46` | `cowrie.client.size` |
| `2026-12-26 00:23:47` | `cowrie.session.params` |
| `2026-12-26 00:23:48` | `cowrie.command.input` |
| `2026-12-26 00:23:48` | `cowrie.command.input` |
| `2026-12-26 00:23:48` | `cowrie.command.input` |
| `2026-12-26 00:23:48` | `cowrie.command.input` |
| `2026-12-26 00:23:48` | `cowrie.command.input` |
| `2026-12-26 00:23:48` | `cowrie.command.input` |
| `2026-12-26 00:23:48` | `cowrie.command.input` |
| `2026-12-26 00:23:48` | `cowrie.command.input` |
| `2026-12-26 00:23:48` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `2.57.122[.]209` to AbuseIPDB if not already reported
- [ ] Block `2.57.122[.]209` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-927f64478886

| Field | Detail |
|---|---|
| **Source IP** | `2.57.122[.]209` |
| **First Seen** | 2026-12-26 00:25 |
| **Last Seen** | 2026-12-26 00:25 |
| **Session Duration** | 10s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_76abfca60f48e8c92063aee213d20d20_small_control'"'"' '"'"'check_76abfca60f48e8c92063aee213d20d20'"'"'', printf '\n%s|%s\n' 'check_76abfca60f48e8c92063aee213d20d20_small_control' 'check_76abfca60f48e8c92063aee213d20d20', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_76abfca60f48e8c92063aee213d20d20_small_math'"'"' "$((470*264+19))"', (470*264+19, printf '\n%s|%s\n' 'check_76abfca60f48e8c92063aee213d20d20_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-26 00:25:46` | `cowrie.session.connect` |
| `2026-12-26 00:25:46` | `cowrie.client.version` |
| `2026-12-26 00:25:46` | `cowrie.client.kex` |
| `2026-12-26 00:25:49` | `cowrie.login.success` |
| `2026-12-26 00:25:52` | `cowrie.client.size` |
| `2026-12-26 00:25:53` | `cowrie.session.params` |
| `2026-12-26 00:25:53` | `cowrie.command.input` |
| `2026-12-26 00:25:53` | `cowrie.command.input` |
| `2026-12-26 00:25:53` | `cowrie.command.input` |
| `2026-12-26 00:25:53` | `cowrie.command.input` |
| `2026-12-26 00:25:53` | `cowrie.command.input` |
| `2026-12-26 00:25:53` | `cowrie.command.input` |
| `2026-12-26 00:25:53` | `cowrie.command.input` |
| `2026-12-26 00:25:53` | `cowrie.command.input` |
| `2026-12-26 00:25:53` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `2.57.122[.]209` to AbuseIPDB if not already reported
- [ ] Block `2.57.122[.]209` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-d925762f46c1

| Field | Detail |
|---|---|
| **Source IP** | `180.168.24[.]186` |
| **First Seen** | 2026-12-26 00:25 |
| **Last Seen** | 2026-12-26 00:25 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-26 00:25:58` | `cowrie.session.connect` |
| `2026-12-26 00:25:58` | `cowrie.client.version` |
| `2026-12-26 00:25:58` | `cowrie.client.kex` |
| `2026-12-26 00:25:58` | `cowrie.login.success` |
| `2026-12-26 00:25:59` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `180.168.24[.]186` to AbuseIPDB if not already reported
- [ ] Block `180.168.24[.]186` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-687d1ff24a16

| Field | Detail |
|---|---|
| **Source IP** | `2.57.122[.]209` |
| **First Seen** | 2026-12-26 00:27 |
| **Last Seen** | 2026-12-26 00:28 |
| **Session Duration** | 11s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_649f3bf7a0a4cb31b9b31f4cf5634358_small_control'"'"' '"'"'check_649f3bf7a0a4cb31b9b31f4cf5634358'"'"'', printf '\n%s|%s\n' 'check_649f3bf7a0a4cb31b9b31f4cf5634358_small_control' 'check_649f3bf7a0a4cb31b9b31f4cf5634358', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_649f3bf7a0a4cb31b9b31f4cf5634358_small_math'"'"' "$((835*487+55))"', (835*487+55, printf '\n%s|%s\n' 'check_649f3bf7a0a4cb31b9b31f4cf5634358_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-26 00:27:51` | `cowrie.session.connect` |
| `2026-12-26 00:27:51` | `cowrie.client.version` |
| `2026-12-26 00:27:52` | `cowrie.client.kex` |
| `2026-12-26 00:27:55` | `cowrie.login.success` |
| `2026-12-26 00:27:57` | `cowrie.client.size` |
| `2026-12-26 00:27:58` | `cowrie.session.params` |
| `2026-12-26 00:27:59` | `cowrie.command.input` |
| `2026-12-26 00:27:59` | `cowrie.command.input` |
| `2026-12-26 00:27:59` | `cowrie.command.input` |
| `2026-12-26 00:27:59` | `cowrie.command.input` |
| `2026-12-26 00:27:59` | `cowrie.command.input` |
| `2026-12-26 00:27:59` | `cowrie.command.input` |
| `2026-12-26 00:27:59` | `cowrie.command.input` |
| `2026-12-26 00:27:59` | `cowrie.command.input` |
| `2026-12-26 00:27:59` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `2.57.122[.]209` to AbuseIPDB if not already reported
- [ ] Block `2.57.122[.]209` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-9e79d2ada755

| Field | Detail |
|---|---|
| **Source IP** | `47.236.108[.]134` |
| **First Seen** | 2026-12-26 00:29 |
| **Last Seen** | 2026-12-26 00:29 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-26 00:29:34` | `cowrie.session.connect` |
| `2026-12-26 00:29:34` | `cowrie.client.version` |
| `2026-12-26 00:29:34` | `cowrie.client.kex` |
| `2026-12-26 00:29:36` | `cowrie.login.success` |
| `2026-12-26 00:29:38` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `47.236.108[.]134` to AbuseIPDB if not already reported
- [ ] Block `47.236.108[.]134` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-be44ecba517d

| Field | Detail |
|---|---|
| **Source IP** | `2.57.122[.]209` |
| **First Seen** | 2026-12-26 00:30 |
| **Last Seen** | 2026-12-26 00:30 |
| **Session Duration** | 11s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_27b0baa149e85c08f62ade13efef8f0e_small_control'"'"' '"'"'check_27b0baa149e85c08f62ade13efef8f0e'"'"'', printf '\n%s|%s\n' 'check_27b0baa149e85c08f62ade13efef8f0e_small_control' 'check_27b0baa149e85c08f62ade13efef8f0e', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_27b0baa149e85c08f62ade13efef8f0e_small_math'"'"' "$((191*210+73))"', (191*210+73, printf '\n%s|%s\n' 'check_27b0baa149e85c08f62ade13efef8f0e_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-26 00:30:01` | `cowrie.session.connect` |
| `2026-12-26 00:30:02` | `cowrie.client.version` |
| `2026-12-26 00:30:02` | `cowrie.client.kex` |
| `2026-12-26 00:30:05` | `cowrie.login.success` |
| `2026-12-26 00:30:08` | `cowrie.client.size` |
| `2026-12-26 00:30:08` | `cowrie.session.params` |
| `2026-12-26 00:30:09` | `cowrie.command.input` |
| `2026-12-26 00:30:09` | `cowrie.command.input` |
| `2026-12-26 00:30:09` | `cowrie.command.input` |
| `2026-12-26 00:30:09` | `cowrie.command.input` |
| `2026-12-26 00:30:09` | `cowrie.command.input` |
| `2026-12-26 00:30:09` | `cowrie.command.input` |
| `2026-12-26 00:30:09` | `cowrie.command.input` |
| `2026-12-26 00:30:09` | `cowrie.command.input` |
| `2026-12-26 00:30:09` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `2.57.122[.]209` to AbuseIPDB if not already reported
- [ ] Block `2.57.122[.]209` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-6e8818c80fb6

| Field | Detail |
|---|---|
| **Source IP** | `2.57.122[.]209` |
| **First Seen** | 2026-12-26 00:32 |
| **Last Seen** | 2026-12-26 00:32 |
| **Session Duration** | 11s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_cf4667d36f60f41e9de8bbc7d1553877_small_control'"'"' '"'"'check_cf4667d36f60f41e9de8bbc7d1553877'"'"'', printf '\n%s|%s\n' 'check_cf4667d36f60f41e9de8bbc7d1553877_small_control' 'check_cf4667d36f60f41e9de8bbc7d1553877', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_cf4667d36f60f41e9de8bbc7d1553877_small_math'"'"' "$((222*814+4))"', (222*814+4, printf '\n%s|%s\n' 'check_cf4667d36f60f41e9de8bbc7d1553877_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-26 00:32:06` | `cowrie.session.connect` |
| `2026-12-26 00:32:07` | `cowrie.client.version` |
| `2026-12-26 00:32:07` | `cowrie.client.kex` |
| `2026-12-26 00:32:11` | `cowrie.login.success` |
| `2026-12-26 00:32:13` | `cowrie.client.size` |
| `2026-12-26 00:32:14` | `cowrie.session.params` |
| `2026-12-26 00:32:15` | `cowrie.command.input` |
| `2026-12-26 00:32:15` | `cowrie.command.input` |
| `2026-12-26 00:32:15` | `cowrie.command.input` |
| `2026-12-26 00:32:15` | `cowrie.command.input` |
| `2026-12-26 00:32:15` | `cowrie.command.input` |
| `2026-12-26 00:32:15` | `cowrie.command.input` |
| `2026-12-26 00:32:15` | `cowrie.command.input` |
| `2026-12-26 00:32:15` | `cowrie.command.input` |
| `2026-12-26 00:32:15` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `2.57.122[.]209` to AbuseIPDB if not already reported
- [ ] Block `2.57.122[.]209` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-998d393da9bb

| Field | Detail |
|---|---|
| **Source IP** | `2.57.122[.]209` |
| **First Seen** | 2026-12-26 00:34 |
| **Last Seen** | 2026-12-26 00:34 |
| **Session Duration** | 11s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_fdfa616e3fd84ffd93bed6b740f4ffeb_small_control'"'"' '"'"'check_fdfa616e3fd84ffd93bed6b740f4ffeb'"'"'', printf '\n%s|%s\n' 'check_fdfa616e3fd84ffd93bed6b740f4ffeb_small_control' 'check_fdfa616e3fd84ffd93bed6b740f4ffeb', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_fdfa616e3fd84ffd93bed6b740f4ffeb_small_math'"'"' "$((214*168+29))"', (214*168+29, printf '\n%s|%s\n' 'check_fdfa616e3fd84ffd93bed6b740f4ffeb_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-26 00:34:15` | `cowrie.session.connect` |
| `2026-12-26 00:34:16` | `cowrie.client.version` |
| `2026-12-26 00:34:16` | `cowrie.client.kex` |
| `2026-12-26 00:34:20` | `cowrie.login.success` |
| `2026-12-26 00:34:22` | `cowrie.client.size` |
| `2026-12-26 00:34:23` | `cowrie.session.params` |
| `2026-12-26 00:34:24` | `cowrie.command.input` |
| `2026-12-26 00:34:24` | `cowrie.command.input` |
| `2026-12-26 00:34:24` | `cowrie.command.input` |
| `2026-12-26 00:34:24` | `cowrie.command.input` |
| `2026-12-26 00:34:24` | `cowrie.command.input` |
| `2026-12-26 00:34:24` | `cowrie.command.input` |
| `2026-12-26 00:34:24` | `cowrie.command.input` |
| `2026-12-26 00:34:24` | `cowrie.command.input` |
| `2026-12-26 00:34:24` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `2.57.122[.]209` to AbuseIPDB if not already reported
- [ ] Block `2.57.122[.]209` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-d52e12fa399d

| Field | Detail |
|---|---|
| **Source IP** | `2.57.122[.]209` |
| **First Seen** | 2026-12-26 00:36 |
| **Last Seen** | 2026-12-26 00:36 |
| **Session Duration** | 11s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_cfb6f2bfe5bb96022cc76e12eb9c9176_small_control'"'"' '"'"'check_cfb6f2bfe5bb96022cc76e12eb9c9176'"'"'', printf '\n%s|%s\n' 'check_cfb6f2bfe5bb96022cc76e12eb9c9176_small_control' 'check_cfb6f2bfe5bb96022cc76e12eb9c9176', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_cfb6f2bfe5bb96022cc76e12eb9c9176_small_math'"'"' "$((334*702+19))"', (334*702+19, printf '\n%s|%s\n' 'check_cfb6f2bfe5bb96022cc76e12eb9c9176_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-26 00:36:28` | `cowrie.session.connect` |
| `2026-12-26 00:36:29` | `cowrie.client.version` |
| `2026-12-26 00:36:29` | `cowrie.client.kex` |
| `2026-12-26 00:36:32` | `cowrie.login.success` |
| `2026-12-26 00:36:34` | `cowrie.client.size` |
| `2026-12-26 00:36:35` | `cowrie.session.params` |
| `2026-12-26 00:36:36` | `cowrie.command.input` |
| `2026-12-26 00:36:36` | `cowrie.command.input` |
| `2026-12-26 00:36:36` | `cowrie.command.input` |
| `2026-12-26 00:36:36` | `cowrie.command.input` |
| `2026-12-26 00:36:36` | `cowrie.command.input` |
| `2026-12-26 00:36:36` | `cowrie.command.input` |
| `2026-12-26 00:36:36` | `cowrie.command.input` |
| `2026-12-26 00:36:36` | `cowrie.command.input` |
| `2026-12-26 00:36:36` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `2.57.122[.]209` to AbuseIPDB if not already reported
- [ ] Block `2.57.122[.]209` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-588cfcbedaeb

| Field | Detail |
|---|---|
| **Source IP** | `2.57.122[.]209` |
| **First Seen** | 2026-12-26 00:38 |
| **Last Seen** | 2026-12-26 00:38 |
| **Session Duration** | 13s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_354d8e2484b6524c6f76db19e03b736f_small_control'"'"' '"'"'check_354d8e2484b6524c6f76db19e03b736f'"'"'', printf '\n%s|%s\n' 'check_354d8e2484b6524c6f76db19e03b736f_small_control' 'check_354d8e2484b6524c6f76db19e03b736f', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_354d8e2484b6524c6f76db19e03b736f_small_math'"'"' "$((685*713+66))"', (685*713+66, printf '\n%s|%s\n' 'check_354d8e2484b6524c6f76db19e03b736f_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-26 00:38:30` | `cowrie.session.connect` |
| `2026-12-26 00:38:31` | `cowrie.client.version` |
| `2026-12-26 00:38:31` | `cowrie.client.kex` |
| `2026-12-26 00:38:35` | `cowrie.login.success` |
| `2026-12-26 00:38:37` | `cowrie.client.size` |
| `2026-12-26 00:38:38` | `cowrie.session.params` |
| `2026-12-26 00:38:39` | `cowrie.command.input` |
| `2026-12-26 00:38:39` | `cowrie.command.input` |
| `2026-12-26 00:38:39` | `cowrie.command.input` |
| `2026-12-26 00:38:39` | `cowrie.command.input` |
| `2026-12-26 00:38:39` | `cowrie.command.input` |
| `2026-12-26 00:38:39` | `cowrie.command.input` |
| `2026-12-26 00:38:39` | `cowrie.command.input` |
| `2026-12-26 00:38:39` | `cowrie.command.input` |
| `2026-12-26 00:38:39` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `2.57.122[.]209` to AbuseIPDB if not already reported
- [ ] Block `2.57.122[.]209` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### Additional priority cases (44) — compact view

| Case | Severity | Source IP | First Seen | Auth | Cmds | DL | TTPs |
|---|---|---|---|---|---|---|---|
| IR-f45f55531c3e | HIGH | `2.57.122[.]209` | 2026-12-26 00:40 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-8e153de330dd | HIGH | `2.57.122[.]209` | 2026-12-26 00:42 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-f40ae682c54f | HIGH | `2.57.122[.]209` | 2026-12-26 00:45 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-dc109ba3eb7e | HIGH | `2.57.122[.]209` | 2026-12-26 00:47 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-d4a920036bdb | HIGH | `2.57.122[.]209` | 2026-12-26 00:48 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-5a5fee1fd373 | HIGH | `2.57.122[.]209` | 2026-12-26 00:50 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-333b82751dd4 | HIGH | `2.57.122[.]209` | 2026-12-26 00:52 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-8d86d84e59a6 | HIGH | `2.57.122[.]209` | 2026-12-26 00:54 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-91465ee430f5 | HIGH | `2.57.122[.]209` | 2026-12-26 00:56 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-4692c3ee1f81 | HIGH | `2.57.122[.]209` | 2026-12-26 00:58 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-464a6cf48277 | HIGH | `49.51.198[.]168` | 2026-12-26 01:00 | Y | 0 | 0 | `T1078` |
| IR-d4d95bbd17b0 | HIGH | `80.94.92[.]55` | 2026-12-26 01:20 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-a824abf8fcab | HIGH | `80.94.92[.]55` | 2026-12-26 01:22 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-8ea69c835575 | HIGH | `80.94.92[.]55` | 2026-12-26 01:25 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-b16228098669 | HIGH | `80.94.92[.]55` | 2026-12-26 01:28 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-f18171218a41 | HIGH | `36.213.16[.]23` | 2026-12-26 01:28 | Y | 1 | 0 | `T1078 · T1592` |
| IR-d5b578763dab | HIGH | `50.6.204[.]202` | 2026-12-26 01:29 | Y | 0 | 0 | `T1078 · T1592` |
| IR-00346db15622 | HIGH | `101.36.116[.]204` | 2026-12-26 01:30 | Y | 0 | 0 | `T1078 · T1592` |
| IR-121f8e86e750 | HIGH | `156.231.140[.]232` | 2026-12-26 01:30 | Y | 0 | 0 | `T1078 · T1592` |
| IR-4fe985b89d77 | HIGH | `80.94.92[.]55` | 2026-12-26 01:31 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-66d0726e0eb1 | HIGH | `103.143.10[.]140` | 2026-12-26 01:32 | Y | 0 | 0 | `T1078 · T1592` |
| IR-c0e4ebac4987 | HIGH | `191.209.31[.]137` | 2026-12-26 01:33 | Y | 0 | 0 | `T1078 · T1592` |
| IR-29d04ce7d02f | HIGH | `80.94.92[.]55` | 2026-12-26 01:34 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-879d7aa34de3 | HIGH | `43.152.242[.]156` | 2026-12-26 01:34 | Y | 0 | 0 | `T1078 · T1592` |
| IR-fa0e68de880a | HIGH | `81.68.238[.]92` | 2026-12-26 01:35 | Y | 0 | 0 | `T1078 · T1592` |
| IR-4f62101bae61 | HIGH | `80.94.92[.]55` | 2026-12-26 01:37 | Y | 0 | 0 | `T1078 · T1592` |
| IR-a115b1a30d59 | HIGH | `8.222.135[.]252` | 2026-12-26 01:40 | Y | 0 | 0 | `T1078 · T1592` |
| IR-a807370a61bf | HIGH | `47.236.138[.]168` | 2026-12-26 01:41 | Y | 0 | 0 | `T1078 · T1592` |
| IR-5f2190b75bcf | HIGH | `94.125.103[.]130` | 2026-12-26 01:46 | Y | 0 | 0 | `T1078 · T1592` |
| IR-ddedb4a37443 | HIGH | `8.153.101[.]88` | 2026-12-26 01:46 | Y | 0 | 0 | `T1078 · T1592` |
| IR-79d363a7e81e | HIGH | `8.219.219[.]12` | 2026-12-26 01:50 | Y | 0 | 0 | `T1078 · T1592` |
| IR-4f2b5a9723f6 | HIGH | `92.118.39[.]14` | 2026-12-26 02:02 | Y | 1 | 0 | `T1078 · T1083 · T1592` |
| IR-cb4114f8e658 | HIGH | `47.250.88[.]140` | 2026-12-26 02:05 | Y | 2 | 0 | `T1078 · T1105` |
| IR-52b4e44e45f8 | HIGH | `138.226.239[.]233` | 2026-12-26 02:12 | Y | 0 | 0 | `T1078 · T1592` |
| IR-f354d5f86776 | HIGH | `50.6.197[.]187` | 2026-12-26 02:17 | Y | 0 | 0 | `T1078 · T1592` |
| IR-17d6bc663fa2 | HIGH | `161.248.189[.]68` | 2026-12-26 02:18 | Y | 0 | 0 | `T1078 · T1592` |
| IR-fd26157312af | HIGH | `138.226.239[.]234` | 2026-12-26 02:20 | Y | 0 | 0 | `T1078 · T1592` |
| IR-154cbcc46a72 | HIGH | `77.90.185[.]29` | 2026-12-26 02:21 | Y | 0 | 0 | `T1078 · T1592` |
| IR-0d5fb3088d72 | HIGH | `47.80.6[.]31` | 2026-12-26 02:32 | Y | 0 | 0 | `T1078 · T1592` |
| IR-28b282d4491d | HIGH | `2.181.1[.]99` | 2026-12-26 02:32 | Y | 5 | 0 | `T1059.004 · T1078 · T1083` |
| IR-b31747700466 | HIGH | `82.156.216[.]123` | 2026-12-26 02:35 | Y | 0 | 0 | `T1078 · T1592` |
| IR-0cb72a44924e | HIGH | `45.194.92[.]27` | 2026-12-26 02:38 | Y | 0 | 0 | `T1078 · T1592` |
| IR-89598fd6cb80 | HIGH | `35.210.173[.]193` | 2026-12-26 02:40 | Y | 0 | 0 | `T1078 · T1592` |
| IR-9a7954488206 | HIGH | `47.236.42[.]84` | 2026-12-26 02:43 | Y | 0 | 0 | `T1078 · T1592` |

---

## 📡 Reconnaissance Activity — Grouped by Source IP

> Repeated connect/close sessions with no auth success, commands, or downloads.
> Grouped within a 120-minute window per IP to reduce noise.

| IP | Sessions | First Seen | Last Seen | Duration | Login Attempts | TTPs | Severity |
|---|---|---|---|---|---|---|---|
| `139.19.117[.]129` | **2** | 2026-12-26 00:48 | 2026-12-26 02:48 | 0m | 4 | `T1110.001 · T1592` | 🟢 LOW |
| `186.195.16[.]41` | **2** | 2026-12-26 01:06 | 2026-12-26 02:47 | 2m | 0 | `T1592` | 🟢 LOW |
| `104.238.118[.]239` | 1 | 2026-12-26 01:05 | 2026-12-26 01:07 | 120s | 0 | `T1592` | 🟢 LOW |
| `111.33.71[.]238` | 1 | 2026-12-26 00:09 | 2026-12-26 00:09 | 0s | 0 | `T1592` | 🟢 LOW |
| `141.98.11[.]100` | 1 | 2026-12-26 01:00 | 2026-12-26 01:00 | 0s | 0 | `T1592` | 🟢 LOW |
| `176.37.145[.]61` | 1 | 2026-12-26 01:31 | 2026-12-26 01:31 | 10s | 0 | `T1592` | 🟢 LOW |
| `176.98.10[.]59` | 1 | 2026-12-26 02:13 | 2026-12-26 02:13 | 0s | 0 | `T1592` | 🟢 LOW |
| `185.242.226[.]17` | 1 | 2026-12-26 01:43 | 2026-12-26 01:43 | 10s | 0 | `T1592` | 🟢 LOW |
| `195.96.139[.]126` | 1 | 2026-12-26 02:28 | 2026-12-26 02:28 | 1s | 0 | `T1592` | 🟢 LOW |
| `195.96.139[.]241` | 1 | 2026-12-26 01:01 | 2026-12-26 01:01 | 2s | 0 | `T1592` | 🟢 LOW |
| `2.57.122[.]209` | 1 | 2026-12-26 00:00 | 2026-12-26 00:01 | 7s | 1 | `T1110.001 · T1592` | 🟢 LOW |
| `20.40.220[.]198` | 1 | 2026-12-26 00:41 | 2026-12-26 00:41 | 0s | 0 | `T1592` | 🟢 LOW |
| `213.177.179[.]80` | 1 | 2026-12-26 01:11 | 2026-12-26 01:11 | 10s | 0 | `T1592` | 🟢 LOW |
| `35.210.173[.]193` | 1 | 2026-12-26 02:40 | 2026-12-26 02:40 | 3s | 0 | `T1592` | 🟢 LOW |
| `35.210.235[.]198` | 1 | 2026-12-26 02:47 | 2026-12-26 02:47 | 0s | 0 | `T1592` | 🟢 LOW |
| `36.233.123[.]62` | 1 | 2026-12-26 02:35 | 2026-12-26 02:35 | 31s | 0 | `T1592` | 🟢 LOW |
| `47.250.88[.]140` | 1 | 2026-12-26 02:05 | 2026-12-26 02:05 | 0s | 0 | `T1592` | 🟢 LOW |
| `49.51.198[.]168` | 1 | 2026-12-26 01:00 | 2026-12-26 01:00 | 0s | 0 | `T1592` | 🟢 LOW |
| `64.62.197[.]137` | 1 | 2026-12-26 00:27 | 2026-12-26 00:27 | 2s | 0 | `T1592` | 🟢 LOW |
| `64.62.197[.]150` | 1 | 2026-12-26 01:27 | 2026-12-26 01:27 | 4s | 0 | `T1592` | 🟢 LOW |
| `66.132.172[.]134` | 1 | 2026-12-26 01:46 | 2026-12-26 01:46 | 14s | 0 | `T1592` | 🟢 LOW |
| `66.132.186[.]203` | 1 | 2026-12-26 01:48 | 2026-12-26 01:48 | 15s | 0 | `T1592` | 🟢 LOW |
| `66.132.224[.]232` | 1 | 2026-12-26 01:47 | 2026-12-26 01:47 | 15s | 0 | `T1592` | 🟢 LOW |
| `80.94.92[.]55` | 1 | 2026-12-26 01:17 | 2026-12-26 01:18 | 6s | 1 | `T1110.001 · T1592` | 🟢 LOW |
| `81.244.83[.]64` | 1 | 2026-12-26 01:07 | 2026-12-26 01:07 | 0s | 0 | `T1592` | 🟢 LOW |
| `85.217.140[.]29` | 1 | 2026-12-26 00:08 | 2026-12-26 00:08 | 0s | 0 | `T1592` | 🟢 LOW |
| `92.118.39[.]14` | 1 | 2026-12-26 02:01 | 2026-12-26 02:02 | 7s | 1 | `T1110.001 · T1592` | 🟢 LOW |
| `95.46.67[.]63` | 1 | 2026-12-26 02:37 | 2026-12-26 02:37 | 12s | 0 | `T1592` | 🟢 LOW |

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
| `94.125.103[.]130` | NL | Intezio Worldwide Limited | **100** ⚠️ | 50 |
| `47.236.138[.]168` | SG | Alibaba Cloud LLC | **100** ⚠️ | 2 |
| `36.233.123[.]62` | TW | Chunghwa Telecom Data Communication Business Group | **100** ⚠️ | 2 |
| `80.94.92[.]55` | RO | TECHOFF SRV LIMITED | **100** ⚠️ | 50 |
| `77.90.185[.]29` | LT | IIC RAIL LIMITED | **100** ⚠️ | 50 |
| `47.236.42[.]84` | SG | Alibaba Cloud LLC | **100** ⚠️ | 3 |
| `176.37.145[.]61` | UA | Lanet Network Ltd | **100** ⚠️ | 19 |
| `8.153.101[.]88` | CN | Aliyun Computing Co.LTD | **100** ⚠️ | 7 |
| `43.152.242[.]156` | TH | Tencent Building, Kejizhongyi Avenue | **100** ⚠️ | 2 |
| `2.57.122[.]209` | RO | TECHOFF SRV LIMITED | **100** ⚠️ | 50 |

---

## 🎯 Top TTPs Observed (MITRE ATT&CK)

| TTP ID | Count |
|---|---|
| [T1592](https://attack.mitre.org/techniques/T1592) | 81 |
| [T1078](https://attack.mitre.org/techniques/T1078) | 70 |
| [T1059.004](https://attack.mitre.org/techniques/T1059/004) | 34 |
| [T1110.001](https://attack.mitre.org/techniques/T1110/001) | 6 |
| [T1083](https://attack.mitre.org/techniques/T1083) | 2 |

---

## 🔕 False Positive Summary (13 filtered)

| Reason | Count |
|---|---|
| AbuseIPDB score 0 below threshold 25 | 9 |
| AbuseIPDB score 24 below threshold 25 | 1 |
| Mass-scanner pattern: no commands, no downloads, ≤2 login attempts | 3 |

> FP threshold: AbuseIPDB score < 25. Known scanner ISPs auto-filtered.

---

## ⚙️ Pipeline Health

| Tool | Role | Status |
|---|---|---|
| Tool 05  | Network Monitor (port 2222) | ✅ HEALTHY |
| Tool 26  | Incident Timeline Generator | ✅ 112 cases |
| Tool 34  | Credential Extractor        | ✅ 141 attempts |
| Tool 35  | SSH Fingerprint Aggregator  | ✅ 19 fingerprints |
| Tool 36  | Command Clustering          | ✅ 38 clusters |
| Tool 27  | Threat Intel Feeder         | ✅ 68 IPs enriched |
| Tool 29  | False Positive Tracker      | ✅ 13 filtered (11.6%) |
| Tool 30  | Metric Exporter             | ✅ stats.json written |
| Tool 30b | ASN Clustering              | ✅ 32 ASNs |
| Tool 31  | Malware Analyzer            | ✅ 49 files |
| Tool 33  | YARA Classifier             | ✅ 39 classified |
| Tool 28  | SOC Handover Report         | ✅ This report (v2.2) |

> **Report grouping:** 69 priority case(s) shown individually · 28 recon entry/entries in table (2 group(s) consolidating 4 session(s)).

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
_Report time: 2026-12-26T03:43:42Z_
